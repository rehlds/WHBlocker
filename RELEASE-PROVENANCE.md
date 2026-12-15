# WHBlocker release provenance (work in progress)

This is an inventory of surviving evidence, **not** a release list and not a grant of rights to original binaries. Dates are as displayed by the forum; the archived time zone has not been established. A forum attachment date, a build date, and an original publication date are distinct. No binary was executed or checksum verified for this inventory.

## Primary author thread

[s1lent's opening post](https://c-s.net.ua/forum/topic59883.html?mode=linear) dates to **2014-02-27**. Its opening post was edited over time, so that date does not date the versions now listed in it. The [forum's attachment index](https://c-s.net.ua/ipb.html?act=attach&code=showtopic&tid=59883) records attachment additions under author post ID 552109:

| Version(s) | Attachment added to author post |
| --- | --- |
| 1.4.2, 1.4.8, 1.5 | 2014-04-11 |
| 1.5.94 | 2014-04-12 |
| 1.5.129 | 2014-05-08 |
| 1.5.150 | 2014-05-12 |
| 1.5.256 | 2014-05-22 |
| 1.5.300 | 2014-07-15 |
| 1.5.302, 1.5.320 | 2014-07-25 |
| 1.5.326 | 2014-08-06 |
| 1.5.370 | 2014-08-28 |
| 1.5.518 | 2015-01-23 |
| 1.5.528, 1.5.530 | 2015-01-27 |
| 1.5.570, 1.5.597, 1.5.607, 1.5.620, 1.5.625 | 2016-03-05 |
| 1.5.692 | 2017-05-06 |

These dates establish the attachment, not necessarily publication. In particular, 1.4/1.4.2 beta evidence already appears before the April attachment batch. The author changelog also mentions 1.3 Beta; an exact public release date and original archive have not been established.

## Early release announcements recovered from the original C-S.net.ua thread

| Version | Author announcement (forum time) | Surviving binary evidence |
| --- | --- | --- |
| 1.3 Beta | Listed as a beta in the [author changelog](https://c-s.net.ua/forum/topic59883.html?mode=linear); exact date not established. | No ZIP found. |
| 1.3.5 | [2014-02-28 13:06, post #94](https://c-s.net.ua/forum/topic59883s80.html) | Same-day logs report 1.3.5 Beta. No ZIP found. |
| 1.4.2 | [2014-03-11 18:55, post #415](https://c-s.net.ua/forum/topic59883s400.html) | [March 12 runtime reports 1.4.2 Beta](https://c-s.net.ua/forum/topic59883s420.html). The author labels the file attached April 11 *Mini-Stable*; it is not established to be the same binary as the March beta. |
| 1.4.7 | [2014-03-23 18:05, post #849](https://c-s.net.ua/forum/topic59883s840.html) | No ZIP found. The same page contains a user's report of running the preceding 1.4.6 build. |
| 1.4.8 | [2014-03-23 19:50, post #858](https://c-s.net.ua/forum/topic59883s840.html) | The author labels the April 11 attachment *Stable*. April 11 is the attachment date, not the announcement date. |

The author changelog also mentions 1.3.3, 1.4, 1.4.1, 1.4.5 and 1.4.6. No reliable evidence for version numbers 1.0–1.2 or any ZIP earlier than 1.4.2 Mini-Stable was located in this pass. Attachment listings do not establish checksums or confirm that a file is presently retrievable.

## Other surviving attachments

| Version | Another user's attachment date |
| --- | --- |
| 1.5.626 | 2017-02-14 |
| 1.5.690 | 2017-04-06 |
| 1.5.692 | 2017-04-13 |
| 1.5.695 | 2017-12-13 |
| 1.5.696 | 2018-11-06 |
| 1.5.697 | 2020-05-26 |

The 1.5.697 mirror is attached at 14:50; [the uploader's post](https://c-s.net.ua/forum/topic59883s5280.html) follows at 14:53. The original release date remains unknown. The [1.5.696 discussion](https://c-s.net.ua/forum/topic59883s5240.html) already establishes its existence in November 2018, before other copies posted in 2019. The [AGHL thread](https://aghl.ru/forum/viewtopic.php?f=19&t=1704) is another lead; an accessible original post or snapshot still needs to be recovered.

## Before importing a release

- Obtain the original bytes and record the author post/attachment and SHA-256. Do not equate rebuilt or modified copies with the original.
- Cite a dated author announcement or original distribution record. Mark dates as unknown where necessary instead of using a mirror date as the release date.
- Record original publication in release notes separately from GitHub import time. GitHub sets `published_at` on publication and does not provide a backdate parameter.
- Check original binary redistribution terms before making releases public. The license of a third-party backup does not establish permission for the original binaries.
