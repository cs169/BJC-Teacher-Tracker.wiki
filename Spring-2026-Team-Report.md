## Summary
BJC Teacher Tracker is a Ruby on Rails web application for the Beauty and Joy of Computing program at UC Berkeley. Its main purpose is to manage teachers who sign up to use BJC curriculum materials, especially protected teacher resources. Teachers can register, manage their own information, and, once approved, access protected solutions/content; admins use the app as a central dashboard to review teacher requests, approve or deny access, request more information, and track teacher/school participation.

In practice, the app is both an access-control portal and an admin operations tool. It lets admins manage teacher profiles, schools, email templates, workshops/PD attendance, duplicate records, teacher statistics, and communication workflows. The newer work done this semester adds more operational polish: email editing/validation, server-side table pagination and sorting, PD attendance improvements, AWS SES delivery tracking concepts, school-data cleanup, teacher verification notes, and MailBluster synchronization. 

## Epics and Major Features Completed
Mailbluster Integration to send out emails to active teachers
* [PR 410](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/410)


Using AWS to see what emails bounced to exclude those teachers from the mailing list
* [PR 418](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/418)
* [PR 419](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/419)
* [PR 420](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/420)
* [PR 421](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/421)
* [PR 422](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/422)
* [PR 423](https://github.com/beautyjoy/BJC-Teacher-Tracker/pull/423)

## Future Work
* Rails 6 → 7 upgrade: Rails 6 is approaching end-of-life. Upgrading gets better ActiveRecord APIs, and better security. High effort but the right next infrastructure investment.
* CI fully green: The test suite has flaky or broken tests unrelated to our features. 3 tests always fail and a couple other are non-deterministic
* Move off Webpacker: It is a good start for a smoother Rails 7 upgrade.
* Refactor merge controller to remove redundancies

## Advice and Notes to the Next Team
* invest time in the setup
* make sure everyone has access to all the
* platforms/programs
* make sure everyone understands the app
* communicate often and early (give feedback on PRs)
* make written meeting notes to revisit later
* don’t use Windows
* brainstorm with your team partners on persisting issues
* document well all the implementations you made
* maintain a checklist of all the features to implement (or use issues)

## Our Final Presentation
https://drive.google.com/file/d/1Xj44KeMtIuvhBCNZdkzCakz1d1l4JW3-/view