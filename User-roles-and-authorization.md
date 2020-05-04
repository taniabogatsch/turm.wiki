## User roles and authorization

The following applies to all logged in users:

* There are three user roles: _admin_, _creator_ and _user_.
* In addition to these, users be _editors_ and/or _instructors_.
* Additionally, users can have _inactive_ accounts.

### Course management

Page can be accessed by: admins, creators, editors, instructors. Accounts must be activated.

**Left navigation:**
- _New Course_: Creation of new courses.
   - admin, creator
- _Open Course_: Open course drafts or active courses.
   - admin, creator/editor of the course
- _Drafts_: Non-active courses.
   - admin, creator/editor of the course
- _Active courses_: Courses visible to other users of the system.
   - admin, creator/editor/instructor of the course
- _Expired courses_: Courses that were visible once but are not yet deleted.
   - admin, creator/editor/instructor of the course

**Course draft:**
- _Edit_: admin, creator/editor of the course
- _Validate_: admin, creator/editor of the course
- _Activate_: admin, creator of the course
- _Delete_: admin, creator of the course

**Active course:**
- _Edit_: admin, creator/editor of the course
- _Expire_: admin, creator of the course

**Draft list:**
- _Edit_: admin, creator/editor of the course
- _Download_: admin, creator/editor of the course
- _Duplicate_: admin, creator of the course
- _Delete_: admin, creator of the course

**Active courses list:**
- _GoTo_: admin, creator/editor/instructor of the course
- _Edit_: admin, creator/editor of the course
- _Download_: admin, creator/editor of the course
- _Participants_: admin, creator/editor/instructor of the course

**Expired courses list:**
- _Participants_: admin, creator/editor/instructor of the course
- _Delete_: admin, creator of the course