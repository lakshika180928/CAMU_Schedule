# Ex08 CAMU Schedule using Bootstrap
## Date:05/12/2026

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
<html>
    <head>
        <title>My Timetable</title>
    </head>
<body>
<center>
    
    <h2>TIME TABLE-Lakshika S (26019050)</h1>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
  <table class="table">
        <tr class ="bg-primary">
        <th>Day/Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
       </tr>
       <tr class="bg-success">
        
        <th>8:00-9:30</th>
        <td >CA</td>
        <td>CDS</td>
        <td>Cyber</td>
        <td>DE</td>
        <td>Statistics</td>
        <td>Python</td>
       </tr>
       <tr class="bg-warning">
        
        <th>9:45-11:15</th>
        <td>DE</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>Statistics</td>
        <td>FREE SLOT</td>
        <td>FWAD</td>
       </tr>
       <tr class="bg-danger">
        
        <th>11:30-12:15</th>
        <td>Mentor Meet</td>
        <td>LUNCH</td>
        <td>MentorMeet</td>
        <td>Free Slot</td>
        <td>Mentor Meet</td>
        <td>Mentor Meet</td>
       </tr>
       <tr class="bg-info">
        
        <th>12:15-1:00</th>
        <td> LUNCH</td>
        <td>MENTOR MEET</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
        <td>LUNCH</td>
       </tr>
       <tr class="bg-success">
        
        <th>1:15-2:44</th>
        <td>FREE SLOT</td>
        <td>Cyber</td>
        <td>FREE SLOT</td>
        <td>CA</td>
        <td>FWAD</td>
        <td>FWAD</td>
       </tr>
       <tr class="bg-warning">
        
        <th>3:00-4:30</th>
        <td>EDM</td>
        <td>EDM</td>
        <td>Python</td>
        <td>CA</td>
        <td>PYthon</td>
        <td>FREE SLOT</td>
       </tr>
    </table>
</center>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot (139).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
