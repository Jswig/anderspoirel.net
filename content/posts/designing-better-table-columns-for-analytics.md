---
title: "Designing better table columns for analytics"
date: 2026-11-15T20:05:27-08:00
tags: []
draft: false
assumed_audience: "data and analytics engineers"
---

Much of the existing literature on data modeling for analytics focuses on the
high-level design of tables: choosing a table's grain, using one big table versus a star
schema, or tracking historical attribute values. In this post, I want to focus on an aspect
of data modeling that receives less attention: the design of individual table columns.

I will cover what goes into making a column that won't be misinterpreted or misused,
starting with naming conventions and building up to design choices for different data
types.

## General column naming

Clear column names are the best tool at your disposal to ensure end users understand
you data model and downstream analyses. While you can (and should!)
pack a lot of context into column comments, comments might not show up once the column is
pulled into a join result, a graph axis label in a plot, or a table header in an
agent-genereated report. In effect, names are the documentation that will most
reliably make it to end users.

Moreover, column comment can be updated any time, whereas changing a name will often be
be a breaking change. So it's worth the upfront effort to get the column names right.

With this in mind, avoid abbreviations in column names. When is doubt, I prefer to be
slightly verbose, even if the resulting name is akward. To illustrate, which version of
this table will be easier to understand?

```sql
create table dev_rec_sess (
  sess_id integer,
  rec_nm varchar,
  rec_id integer,
  pwr_cycle_id integer,
  start timestamp_tz,
  stop timestamp_tz
);

create table device_recording_sessions (
  session_id integer,
  recorder_name varchar,
  recorder_id integer,
  power_cycle_id integer,
  started_at timestamp_tz,
  stopped_at timestamp_tz
);
```
Use a consistent case for column names — even though many systems let you mix cases.
I recommend using the default one in your system, which will either be `ALL_CAPS` or
`snake_case`[^1]. Using the same example as before, this is a lot less nice to read
than the alternative:

```sql
create table device_recording_sessions (
  "session_Id" integer,
  "Recorder_name" varchar,
  "recorderId" integer,
  "Powercycle_Id" integer,
  "startedAt" timestamp_tz,
  "stoppedAt" timestamp_tz
);
```

Group related columns in the table, and add a shared prefix to columns that refer to the
same entity, especially if it's not the entity that defines the "grain" of your table.
Compare these two versions of the same table:

```sql
create table orders (
  order_id integer,
  unit_count integer,
  gross_amount_usd decimal(18, 2),
  product_name varchar,
  product_line varchar,
  product_category varchar,
  sales_representative varchar,
  sales_account varchar,
  sales_territory varchar,
  sales_region varchar,
  submitted_at timestamp_tz
);

create table orders (
  order_id integer,
  unit_count integer,
  gross_amount_usd decimal(18, 2),
  account varchar,
  product varchar,
  category varchar,
  region varchar,
  territory varchar,
  line varchar,
  representative varchar,
  submitted_at timestamp_tz
);
```

In the first, it's immediately clear what each text attribute describes. In the second,
there is room for misinterpreation: is `account` the customer login or the sales account?
And what does `line` describe?

## Identifiers

You want an easy way to distinguish source system identifiers from
surrogate keys generated for the data warehouse, since both often will live side-by-side
in a table. I recommend a suffix in the column name, such as `<entity>_<system>_id`
for source system keys and `<entity>_key` for surrogate keys. In the following table,
it's immediately clear which attribute will let you look up a ticket in the source system:

```sql
create table support_tickets (
  support_ticket_key integer,
  intercom_ticket_id varchar,
  created_by_customer_email varchar,
  ...
)
```

## Text

There are really four different kinds of text-valued data to consider when modeling
for analytics[^2].

First are source system identifiers that happen to be strings. Think order codes, flight
booking references, and so on. You can leave them as-is.

Second are free text fields for notes. You can also leave them alone, except for the
usual trimming and cleanup.

Third are values that aren't free text but aren't restricted to a known set of values
either, which are will be useful to join and aggregate on. Think city names, customer
companies. There it's worth putting a lot of effort into data cleaning such that they
are consistent within a table and between tables (this is a really large topic —
entity reconciliation — that's beyond the scope of this article).

Last are enums, i.e. textual attributes that are restricted to a limited set of values
known in advance. For instance, the names of the subscription tiers offered in your SaaS
are probably an enum, but the names of your customer's companies aren't.

Sometimes there will be an existing standard you can refer to: ISO 4217 for currencies,
ISO 3166 for countries and subdivisions, and the IANA database for timezones. If this is
the case, normalize everything to the standard.

If not, I recommend normalizing them to a single style, usually either `snake_case` or
`Title Case` — `snake_case` probably scans more nicely in code, and `Title Case` reads
more nicely if you pull enum values directly into a chart in your BI tool.

Then there is the treatment of missing values. Avoid `null` in text columns (except for
identifiers), because a naive query will not do the expected thing due to SQL's 3-valued
logic[^3]:

```sql
-- skips null rows
select *
from dim_accounts
where account_holder_email != 'leslie.lamport@acme.co';

-- query to include null rows
select *
from dim_accounts
where account_holder_email is null
   or account_holder_email != 'leslie.lamport@acme.co';
```

Instead, pick a sentinel string value to replace `null` in user-facing tables. It's
important that you pick a single way to represent this sentinel this and use it
consistently across the warehouse (my favorite one is `'Unknown'`). It's never fun to
 start exploring a dataset only to find a mix of `null`, `'NaN'`,`'N/A'` and
`'unknown'`.

In fact, there are often at least two different reasons for a `null` in
text data, which should be treated differently. First is when there could have been a
value in principle, but we just don't know what it was for some reason (`'Unknown'`).

Second is that there was never going to be a value there in the first place
(this often comes up for dimension attributes values that represent when the attribute
was not applicable to a row in the related facts[^4]). I like using `'Not Applicable'`
for those.

This distinction will be analytically relevant: `credit_card_issuer` = `'Unknown'`
in a model for payments means that we weren't able to record the issuer for some reason
(perhaps an API failure), whereas `'Not Applicable'` means that the payment was not made
by credit card.

Sometimes you will needs even more kinds of "no value recorded", e.g. for late-arriving
attributes.

## Numbers

Numeric columns are deceptively hard to get right since they can represent so many
things: an integer might be a count, a rank, or just an arbitrary identifier. And all
sorts of different measurements will be stored as a floating point number.

Count of an entity should be explicitly labeled. I like to use  `<entity>_count`, for
example `user_count` in an monthly aggregate table.

Next, a proportion between two counts should also be explicit — `x/y` is a proportion
if `x` counts a subset of a count `y` e.g. the proportion of produced pieces that were
defective. I like a `_proportion` suffix for those. You should store proportions as a
number between 0 and 1 instead of a percentage, since downstream computations will be
more convenient with the 0-1 scale, and most BI tools can format this as a percentage
for display.

You can come up with similar conventions for ratios (`x/y` where `x` is not a subset of
`y`, `<x>_to_<y>_ratio`), relative differences (`(x-y)/y`, `<x>_to_<y>_relative_diff`),
and any other dimensionless quantity. As with proportions, the unit scale will be more
convenient than percentages (e.g. store a 1.4 ratio instead of 140%).

Finally there are quantities with a dimension (think physical measurements). Take a
`propeller_rotation_speed` column. Is it radians per second? rotations per minute?
degrees per second? You need a systematic naming scheme that makes the dimensions
explicit. Here's my favorite one: full words, multiplication separated by an underscore
(`_`) and the numerator and denominator separated by `_per_`. For instance,
`propeller_rotations_per_minute`.

Unlike text data, always use `null` for unknown in a numeric column. Non-`null`
sentinels are dangerous because they misbehave in aggregate functions. This is
the classic example: if I run the following query against a table that uses `-1` a
sentinel for a missing value in a `DECIMAL` column, I will get the wrong answer[^5]:

```sql
-- assume an 'order_items' table with these rows
-- | sku_id | customer_id | unit_price_usd | unit_count |
-- | ------ | ----------- | -------------- | ---------- |
-- | s5346  | c435694     | 20.00          | 15         |
-- | s5346  | c578934     | 10.00          | 50         |
-- | s901   | c234587     | -1.00          | 100        |

select sum(unit_price_usd * unit_count) as known_sales_usd
from order_items;
```

This returns 700, whereas if we used `null` for missing values, `sum()` would skip the
row with a missing price and return the correct total, 800.

## Timestamps

For column naming, both `<event>_at` or `when_<event>` are widespread, good conventions,
pick one. There are two futher decisions to make: what the timestamp represents, and how
it's stored.

It's widely recommended to timestamps that represent a UTC time. Local times have
ambiguity and correctness issues — especially given the lackluster support for timezones
in most warehouses — that I won't repeat here. This also means you should convert
3rd-party system timestamps to UTC if they aren't already.

That being said, sometimes you will want to record a local time in addition to
UTC to make data interpretation easier (for instance, an analyst might want to know the
local time a shipment was delivered). Use a suffix that makes this explicit, e.g.
`<event_at>_local`, and include the local IANA timezone in another column so that
interpretation is unambiguous. Rarely, it will make sense to record a standalone local
timestamp without a corresponding UTC on. This shows up most often for future human
events (think appointments or work schedules).

If your warehouse data types give you the option to store timestamps with an explicit
timezone offset (many, such as BigQuery, don't), I recommend doing so, since it lessens
the risk of mis-interpretation on the client. For instance, the
`snowflake-python-connector` will translate Snowflake `timestamp_ntz` to a naive Python
`datetime` ([which is bad](https://blog.ganssle.io/articles/2019/11/utcnow.html?utm_source=chatgpt.com)),
but will emit a timezone-aware `datetime` for `timestamp_tz`.

Many client systems downcast calendar dates to timestamps, so it's worth using names
that make the interpretation clear regardless of the final type, such as `<event>_date`
and `<event>_date_local`.

For durations, your data warehouse might not have a native data type for this, and even
if it does, it might not be very portable across client systems. Use a floating point
number, in the most natural unit for the context: `user_session_length_minutes`,
`in_flight_time_hours`, and so on.

## Booleans

To get naming conventions out of the way, I like `is_` and `has_` prefixes
for boolean columns: `is_enterprise_account`, `has_credit_card_on_file`.

What's more interesting is what boolean columns say about your overall data model.
While a good entity-relationship modeler will tell you to nearly
[never use a boolean](https://blog.gpkb.org/posts/no-booleans-in-normalised-model/),
in analytics boolean columns do have a defendable use, but as we will see it's narrower
than you might initially think.

Consider this example with six boolean columns:
```sql
create table order_items (
  order_key integer,
  order_code varchar,
  customer_email varchar,
  customer_organization varchar,
  gross_usd decimal(18, 2),
  is_comped_order bool,
  is_part_of_revenue bool,
  is_internal_user bool,
  is_virtual_demo_order bool,
  is_enterprise_account,
  is_personal_account,
  submitted_at timestamp_tz
);
```

On one hand you have attributes like `is_demo` and `is_internal_user`. Do I ever *not*
want to filter out records with `is_virtual_demo_order` or `is_internal_user` in a
standard sales analytics use case? When you see a boolean column, you should be asking
yourself "Could I have been more opinionated as a data modeler"? "Am I presenting the
user with everything that's has been recorded instead of identifying the subset that's
actually analytically relevant"?

Oftentimes you will find that the boolean attribute should be replaced with a filter
upstream. Leaving `is_virtual_demo_order` in the data model just invites a mistake in
the 99.9% of analyses that only care about actual orders.

And on the other hand, consider `is_enterprise_account` and `is_personal_account`. If
they are mutually exclusive, would it not be simpler to have a single `account_type`
column with allowed values `('Personal', 'Enterprise')`? Will I have a proliferation
of boolean attributes as new kinds of accounts are added in the future?[^6]

Finally, groups of booleans, taken together, can pose an interpretation difficulty:
is it possible for `is_comped_order` and `is_part_of_revenue` to be simultaneously true?
Hard to know without checking actual values or the source code, which again invites
interpretation errors. On the other hand, if these can be collapsed into a single enum
text column, these will be no ambiguity as to which values are mutually exclusive.

Sometimes there truly are facts that exist at the same grain, with the same measures and
dimensions, and some but not a supermajority of the analyses filter on a binary yes/no.
Then sure, add the boolean.

{{< break >}}

To encode additional "type" information about how to interpret a column in its name. Data types
likes number, text and times require specially consideration to behave nicely with your
data consumer's typica clients and queriess. Akward
columns can in fact hint at improvements in the overall data model.


[^1]: For instance, Snowflake is default uppercase and will fold any unquoted
identifiers to uppercase, whereas Postgres is default lowercase and will fold any
unquoted identifiers to lowercase.

[^2]: This is partly because most systems do not have good support for enums,
and even if they do, many clients will just interpret them as text values.

[^3]: I've seen even frontier LLMs make this mistake when they forget to check if an
attribute contains nulls.

[^4]: See Ralp Kimball's [Dealing with Nulls in the Dimensional Model](https://www.kimballgroup.com/2003/02/design-tip-43-dealing-with-nulls-in-the-dimensional-model/).

[^5]: For some reason this is an extremely tempting mistake in practice, to the point
that I've encountered it in every data job I've had.

[^6]: This is very similar to the argument against booleans in entity-relationship
modeling. Arguably, the problem is lesser in analytics: since data consistency should
be enforced by the source systems, it it not a problem to encode redundant information
in two mutually exclusive boolean attributes. And you can more reliably count on
data users to do `where is_enterprise_account` than `where account_type = 'Enterprise'`.
