---
layout: page
title: Putnam Competition
subtitle: Saturday 5 December 2026 — registration is open.
permalink: /putnam/
description: >-
  Registration info for the 2026 William Lowell Putnam Mathematical Competition at UTSA
  on Saturday 5 December:
  day schedule, eligibility, and preparation sessions.
---

{%- assign putnam = site.data.club.putnam -%}
<dl class="facts">
  <dt>Date</dt>
  <dd><strong>{{ putnam.date }}</strong></dd>
  <dt>Time</dt>
  <dd><strong>{{ putnam.time }}</strong> (Central){% if putnam.arrive %};
      please arrive by <strong>{{ putnam.arrive }}</strong>{% endif %}</dd>
  <dt>Place</dt>
  <dd>{% if putnam.room != "" and putnam.room %}<strong>{{ putnam.room }}</strong>{% else %}Room to be announced{% endif %}</dd>
  <dt>Format</dt>
  <dd>Four ninety-minute sessions with breaks between them (schedule below).
      A student who leaves the room during a session may not return to it.</dd>
  <dt>Register by</dt>
  <dd><strong>{{ putnam.deadline }}</strong> (UTSA&rsquo;s deadline)</dd>
</dl>

The William Lowell Putnam Mathematical Competition is a North American undergraduate
mathematics competition, entered every December by students at
several hundred institutions. UTSA has been participating yearly since 2006.
The Problem-Solving Club fall sessions emphasize Putnam preparation.

Please consider **registering now**.

**When registering, please use your UTSA e-mail address** (`@my.utsa.edu`),
not a personal one.
The registration form belongs to the national organizers and accepts any address,
but your UTSA address is the one we use to reach you, and it identifies you as a
UTSA student.

<p style="margin-top:1.5rem">
  <a class="btn" href="https://putnam.edvistas.com/datamate/testRegister.aspx?id=bff1f52a-7fa9-4bfe-a02b-85bb7ae70943">Register for the Putnam</a>
</p>

The registration deadline above is UTSA's: the national organizers do not set
one, and ours lets us arrange a room and materials before the Saturday.

**Note:** Sign-up *must* be done individually using the link above.
Sign-in sheets for PS Club do *not* serve as registration.

## On the day

| Session | Time                 |
|---------|----------------------|
| A       | 10:00–11:30 a.m.     |
| B       | 11:45 a.m.–1:15 p.m. |
| Lunch   | 1:15–3:00 p.m.       |
| C       | 3:00–4:30 p.m.       |
| D       | 4:45–6:15 p.m.       |

The sessions run at the same moment across North America, so they start on
time and do not wait for latecomers.

**Bring** your own pens or pencils and your UTSA ID, and nothing else.
Paper is provided.

**No electronic devices** of any kind are allowed in the exam room: no phones,
calculators, smartwatches, earbuds or laptops. They are handed in at check-in
and kept in a separate room, available only during the lunch break.

**Food:** light snacks, drinks and a boxed lunch are provided.
Registered students receive the lunch menu by e-mail.

## Registration eligibility

Undergraduates who have *not* yet received a 4-year college degree. 
All majors are eligible. (Any student may take the Putnam at most four times.)

### Really, (almost) all students are eligible!

Do *not* “wait until next year” to be “better prepared” to take the test.
Start your *freshman year*, and repeat yearly up to 4 times total.
*Every one* of UTSA‘s top-scoring students took the exam multiple times,
and the first time was never the best one 
—but each of them started taking the Putnam their very first year
in the PS Club.
Several UTSA students have taken the Putnam the maximum 4-time limit.

## How the club prepares

{% unless site.data.club.meeting.tba %}We meet {% include meeting.html %}
{% endunless %}We work problems together, and several of the sets this term
close with past Putnam problems (typically among the easier A1, A2,
B1 and B2). 
Past sets are on the [problem sets page]({{ '/problems/' | relative_url }}).
The [mailing list]({{ '/join/' | relative_url }}) carries the deadline
reminders.

*Note:* Attending PS Club meetings is encouraged but not required to enter the Putnam.

## Elsewhere

The competition's official page: exam rules, archive of past problems,
and an FAQ: [maa.org/putnam](https://maa.org/putnam/).
