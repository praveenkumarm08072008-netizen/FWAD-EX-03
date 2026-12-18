# Ex 03 - CRUD Web Application Development Using Django

## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>Student Management System</title>
<style>
  body { font-family: Segoe UI, Arial, sans-serif; background: #f3f3f3; padding: 20px; }
  .card { background: #fff; max-width: 650px; padding: 20px; border-radius: 8px; border: 1px solid #ddd; }
  h2 { font-size: 16px; margin: 0 0 15px; }
  h3 { font-size: 14px; margin: 0 0 10px; font-weight: 500; }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  th { text-align: left; padding: 8px; }
  td { padding: 8px; border-top: 1px solid #eee; }
  .btns { margin-top: 20px; border-top: 1px solid #eee; padding-top: 15px; }
  .btn { border: none; border-radius: 12px; padding: 4px 12px; font-size: 12px; cursor: pointer; margin-right: 6px; }
  .create { background: #d4f0dc; color: #1e7a3c; }
  .read   { background: #d6e6fb; color: #1d5fb8; }
  .update { background: #fbe3d3; color: #b25a1e; }
  .delete { background: #fbd5d5; color: #c0392b; }
</style>
</head>
<body>
<div class="card">
  <h2>Student Management System</h2>
  <h3>Student Records</h3>

  <table>
    <tr>
      <th></th><th>Name</th><th>Register No.</th><th>Department</th>
    </tr>
    {% for s in students %}
    <tr>
      <td><input type="radio" name="selected" value="{{ s.id }}"></td>
      <td>{{ s.name }}</td>
      <td>{{ s.register_number }}</td>
      <td>{{ s.department }}</td>
    </tr>
    {% endfor %}
  </table>

  <div class="btns">
    <button class="btn create" onclick="location.href='/add/'">Create</button>
    <button class="btn read" onclick="location.href='/'">Read</button>
    <button class="btn update" onclick="go('update')">Update</button>
    <button class="btn delete" onclick="go('delete')">Delete</button>
  </div>
</div>

<script>
function go(action) {
  var sel = document.querySelector('input[name="selected"]:checked');
  if (!sel) { alert("Please select a student first"); return; }
  if (action === 'delete' && !confirm("Delete this student?")) return;
  location.href = '/' + action + '/' + sel.value + '/';
}
</script>
</body>
</html>
<h2>Add Student</h2>
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Save</button>
</form>
<a href="{% url 'student_list' %}">Back</a>
<h2>Update Student</h2>
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Update</button>
</form>
<a href="{% url 'student_list' %}">Back</a>
<h2>Delete {{ student.name }}?</h2>
<form method="post">
  {% csrf_token %}
  <button type="submit">Yes, delete</button>
  <a href="{% url 'student_list' %}">Cancel</a>
</form>
```
## OUTPUT
<img width="1678" height="966" alt="Screenshot 2026-12-18 093052" src="https://github.com/user-attachments/assets/6af0380b-b6a2-4283-960e-af9960671f4b" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

