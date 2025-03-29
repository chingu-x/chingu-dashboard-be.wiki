All times are stored in the database in UTC +0. In Prisma,  DateTime is mapped to timestamp(3) by default for a PostgreSQL database. DateTime is in ISO8601 format. Package used is `date-fns-tz` in the frontend. See [#input/dropdownTimezone](https://github.com/chingu-x/chingu-dashboard-be/wiki/Form-Input-types-v2#dropdowntimezone) for more information.

[List of timezones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

`YYYY-MM-DDTHH:mm:ss.sssZ`

The timezone is always UTC (as denoted by suffix z)

## Dates used for chingu voyages
using the voyage schedule as an example,

![](images/timezone-1.png)

> [!NOTE]
> Jim’s time is CDT, GMT-5 during daylight saving, and GMT-6 otherwise

For Voyage 50,

- Voyage Launch will be July 1 noon (12:00) Jim’s time
- Sprints end at 11:59pm (23:59) Sundays Jim’s time (so they would start 00:00 Mondays Jim’s time)
- Sprint check-in will due at the same time as each sprint ends (23:59 sundays Jim’s time)
- Voyage end and project due would be the same as Sprint 6 end  (23:59 sundays Jim’s time)
- For solo project,  completion certificates, and voyage showcase dates, exact times do not matter, so we will set it to 23:59 PST/PDT

## Time zone Conversions
[Time Zone Converter – Time Difference Calculator](https://www.timeanddate.com/worldclock/converter.html?iso=20240701T050000&p1=137&p2=tz_ct&p3=1440&p4=152)  - check for each voyage, as UTC time will change based on US daylight saving

<details>
<summary>
Sample timezone conversion (referencing 3 different locations in the world, US, EU and AU)
</summary>
e.g. voyage start for v50 (UTC time will be stored in the database)

![](images/timezone-2.png)

sprint 2 start

![](images/timezone-3.png)

sprint 2 ends

![](images/timezone-4.png)

</details>


<details>
<summary>Translated to UTC</summary>

|  Event | Date and Time|
| ------------- | ------------- |
| Solo project deadline  | 24 Jun 06:59  |
|  Voyage launch | 1 Jul 17:00 (Monday)  |
| Sprint start | 1(17:00), 8(05:00), 15, 22, 29, 5 |
| Sprint end  | 8(04:59), 15, 22, 29, 5, 12  |
| Voyage end | 12 Aug (04:59) |
| Completion certificate  | 19 Aug 06:59  |
| Voyage showcase | 26 Aug 06:59 |
</details>





















## Resources
[Prisma Schema API | Prisma Documentation](https://www.prisma.io/docs/orm/reference/prisma-schema-reference#datetime)
<br />
[Date.prototype.toISOString() - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)
<br />
[JavaScript Date Tutorial: Get the Timezone Right!](https://www.fullstackfoundations.com/blog/javascript-dates)
[TImezone names (IANA)](https://data.iana.org/time-zones/tzdb-2021a/zone1970.tab)