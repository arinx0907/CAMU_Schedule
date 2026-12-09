# Ex08 CAMU Schedule using Bootstrap
## Date:09/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
camu.html
<html>
<head>
  <title>Time Table</title>
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
  <center> 
        <h3>SLOT TIME TABLE - HARINI SHREE S (26014130)</h3>
        <table class="table">
        <tr class="bg-primary">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr class="bg-danger">
            <th>8:00-9:29</th>
            <td>ENG</td>
            <td>FCC</td>
            <td>ENG</td>
            <td>DE</td>
            <td>FCC</td>
            <td>PY</td>
        </tr>

       <tr class="bg-success">
            <th>9:45-11:14</th>
            <td>DE</td>
            <td>CAL</td>
            <td>FREE SLOT</td>
            <td>PY</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
        </tr>

        <tr class="bg-light">
            <th>11:15-13:00</th>
            <td colspan = "6" align = "center">LUNCH</td>
        </tr>

        <tr class="bg-info">
            <th>13:15-14:45</th>
            <td>FREE SLOT</td>
            <td>CAL</td>
            <td colspan="2">FREE SLOT</td>
            <td colspan="2">FWAD</td>
        </tr>

        <tr class="bg-danger">
            <th>15:00-16:30</th>
            <td colspan ="2">FREE SLOT</td>
            <td>PY</td>
            <td colspan = "3">FREE SLOT</td>
        </tr>
    </table>

    <br><br>
        <table class="table">
        <tr class="bg-primary">
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr class="bg-danger">
            <td>1.</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATIONS (FWAD)</td>
        </tr>

        <tr class="bg-light">
            <td>2.</td>
            <td>19EN101</td>
            <td>COMMUNICATIVE ENGLISH (ENG)</td>
        </tr>

        <tr class="bg-info">
            <td>3.</td>
            <td>19EE404</td>
            <td>DIGITAL ELECTRONICS (DE)</td>
        </tr>

        <tr class="bg-success">
            <td>4.</td>
            <td>19CS547</td>
            <td>FUNDAMENTALS OF CRYPTOCURRENCY (FCC)</td>
        </tr>

        <tr class="bg-warning">
            <td>5.</td>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING (PY)</td>
        </tr>

        <tr class="bg-info">
            <td>6.</td>
            <td>19MA201</td>
            <td>CALCULUS AND MATRIX ALGEBRA (CAL)</td> 
        </tr>
    </table>

  </center>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot (89).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
