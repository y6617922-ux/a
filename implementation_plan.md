# Implementation Plan — Student School, Teacher Reviews, and Parent Portal

This plan outlines the design and steps to:
1. Add a `school` field and a parent tracking token to the `Student` model.
2. Link Django `User` accounts to `Teacher` profiles.
3. Build a custom, beautiful login portal (`/login/`) for teachers and directors.
4. Build a Teacher Review Dashboard (`/teacher/dashboard/`) where teachers can view their assigned classes and write evaluations (ratings and comments) for their students.
5. Build a Parent Progress Portal (`/parents/progress/<token>/`) with interactive attendance metrics, monthly payment status, teacher feedback cards, and custom visualization charts (using Chart.js).
6. Enable sending the progress portal link to parents directly via WhatsApp.

---

## User Review Required

> [!IMPORTANT]
> - **Database Migrations:** We will add a `school` CharField and a `parent_token` UUIDField to the `Student` model, and a `user` OneToOneField to the `Teacher` model. We will generate and execute Django migrations.
> - **Custom Middleware & Routing:** We will modify the global `AdminOnlyMiddleware` to allow public access to `/parents/progress/<token>/` and our custom `/login/` and `/logout/` routes, while routing authenticated teachers to their dashboard and admin/directors to the cockpit.

---

## Proposed Changes

### Database & Models

#### [MODIFY] [models.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/models.py)
- Import `uuid` and `User` model.
- Add `school` CharField to `Student` (`blank=True, default=""`).
- Add `parent_token` UUIDField to `Student` (`default=uuid.uuid4, editable=False, unique=True, null=True, blank=True`).
- Override `Student.save` to generate `parent_token` if missing.
- Add `user` OneToOneField to `Teacher` to associate it with a Django User.
- Define a new `StudentReview` model:
  - `student` (ForeignKey to Student)
  - `teacher` (ForeignKey to Teacher)
  - `course_group` (ForeignKey to CourseGroup)
  - `date` (DateField, defaults to timezone.now)
  - `rating` (choices 1-5, default 5)
  - `attendance_rating` (choices 1-5, default 5)
  - `work_rating` (choices 1-5, default 5)
  - `comment` (TextField)

---

### Forms & Admin

#### [MODIFY] [forms.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/forms.py)
- Add `school` to `StudentForm.Meta.fields`.
- Define a new `StudentReviewForm` to handle review submissions by teachers.

#### [MODIFY] [admin.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/admin.py)
- Update `StudentAdmin` fieldsets to include `school` and a read-only `parent_token`.
- Update `TeacherAdmin` fieldsets to include the linked `user`.
- Register the new `StudentReview` model in the admin panel.

---

### Authentication & Routing

#### [MODIFY] [middleware.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/middleware.py)
- Update `AdminOnlyMiddleware` to:
  - Exclude `/login/`, `/logout/`, and `/parents/progress/` paths.
  - Redirect unauthenticated users to `/login/`.
  - Let teachers access `/teacher/` pages.
  - Redirect logged-in teachers who try to access admin pages to `/teacher/dashboard/`.

#### [MODIFY] [urls.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/urls.py)
- Register routes:
  - `path('login/', views.custom_login, name='login')`
  - `path('logout/', views.custom_logout, name='logout')`
  - `path('teacher/dashboard/', views.teacher_dashboard, name='teacher_dashboard')`
  - `path('teacher/group/<int:group_id>/students/', views.teacher_group_students, name='teacher_group_students')`
  - `path('teacher/student/<int:student_id>/review/', views.teacher_student_review_create, name='teacher_student_review_create')`
  - `path('parents/progress/<uuid:token>/', views.parent_student_progress, name='parent_student_progress')`
  - `path('students/<int:student_id>/send-progress-link/', views.send_progress_link_whatsapp, name='send_progress_link_whatsapp')`

---

### Views & Controller Logic

#### [MODIFY] [views.py](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/core/views.py)
- Implement `custom_login` and `custom_logout`.
- Implement `teacher_dashboard` listing the groups taught by the logged-in teacher.
- Implement `teacher_group_students` listing students in a group, calculating attendance stats, and rendering review statuses.
- Implement `teacher_student_review_create` handling GET (render form) and POST (save review, redirect back).
- Implement `parent_student_progress` view:
  - Fetch student by `parent_token`.
  - Query student's active enrollments, recent payments, and attendance.
  - Calculate attendance rates and build datasets for the progress charts.
  - Pass teacher reviews list.
- Implement `send_progress_link_whatsapp` action to generate a WhatsApp chat link containing the tracking URL and redirecting.

---

### Templates (Views & UI)

#### [NEW] [login.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/login.html)
- A highly aesthetic glassmorphism login screen, featuring modern input styling, glowing effects, and a theme aligned with Centre Tonaroz.

#### [NEW] [teacher_dashboard.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/teacher_dashboard.html)
- A dashboard for teachers listing their assigned CourseGroups with card layouts, student counts, and links to class reviews.

#### [NEW] [teacher_group_students.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/teacher_group_students.html)
- List of students in a class. Displays student names, schools, presence rates, and recent evaluation status with quick actions to review.

#### [NEW] [teacher_student_review_form.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/teacher_student_review_form.html)
- Interactive form to create/edit student reviews with sliders or rating buttons for Global, Attendance, and Work metrics, and a textarea for detailed observations.

#### [NEW] [parent_student_progress.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/parent_student_progress.html)
- A premium, responsive parent portal.
- Includes key info (name, school, level), attendance rate gauge (pie or circle chart), month payment status badge, and teacher reviews timeline.
- Integrates Chart.js to render a history of presence/absence.

#### [MODIFY] [student_detail.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/student_detail.html)
- Add the `school` field to student information.
- Embed a new "Suivi Parent" card with the parent tracking URL, a copy button, and a button to send the link via WhatsApp.
- Render past reviews directly in a tab or section of the student profile.

#### [MODIFY] [student_form.html](file:///c:/Users/ACA%206.DESKTOP-FDS98K7/Downloads/a-main/templates/core/student_form.html)
- Include the `school` input field in the layout.

---

## Verification Plan

### Automated Tests
- Run `python manage.py check` to verify configuration validity.
- Run `python manage.py makemigrations` and `python manage.py migrate` to execute the database upgrades.
- Run `python manage.py test` to execute existing test suites.

### Manual Verification
- Access the Django admin panel and link a test User to a Teacher.
- Add a new student, filling in the `school` field, and verify it saves correctly.
- Copy the parent tracking link from the student profile and open it in the browser to confirm public, credentials-free access to a styled progress dashboard.
- Log in as the test teacher at `/login/`, verify redirection to the teacher dashboard, and write a review for a student.
- Re-check the parent progress page to confirm the teacher's ratings, comments, and the attendance charts render correctly.
- Test the WhatsApp share redirection for the parent portal link.
