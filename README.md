# Ex08 CAMU Schedule using Bootstrap
## Date:03.12.2026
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
BS_table.html

<html>
    <head>
        <title>Slot Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <table class="table table-bordered table-hover">
            <caption>
                <h3 align="center" class="text-primary"><b>SLOT TIME TABLE - U RISHINDER (26008317)</b></h3>
            </caption>
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-warning">
                <th>08:00 AM - 09:30 AM</th>
                <td align="center">PHY</td>
                <td align="center">MAT</td>
                <td align="center">FWAD</td>
                <td align="center">PHY</td>
                <td align="center">PHY</td>
                <td align="center">PS</td>
            </tr>
             <tr class="bg-success">
                <th>10:00 AM - 11:30 AM</th>
                <td align="center">FWAD</td>
                <td align="center">MAT</td>
                <td colspan="4" align="center">FREE SLOT</td>
            </tr>
             <tr class="bg-danger">
                <th>11:30 AM - 01:00 PM</th>
                <td colspan="6" align="center">MENTOR MEET <b>/</b> LUNCH</td>
                </tr>
             <tr class="bg-info">
                <th>01:15 PM - 02:45 PM</th>
                <td align="center">FREE SLOT</td>
                <td align="center">FWAD</td>
                <td align="center">FREE SLOT</td>
                <td align="center">PS</td>
                <td align="center">FREE SLOT</td>
                <td align="center">FREE SLOT</td>
            </tr>
             <tr class="bg-light">
                <th>03:00 PM - 04:30 PM</th>
                <td align="center">EDM</td>
                <td align="center">FREE SLOT</td>
                <td align="center">CDS</td>
                <td align="center">BEEE</td>
                <td align="center">EDM</td>
                <td align="center">FREE SLOT</td>
            </tr>
        </table>
        <br>
        <br>
        <table class="table table-bordered table-hover table-striped">
            <tr>
                <th><b>S.No</b></th>
                <th><b>SUBJECT CODE</b></th>
                <th><b>SUBJECT NAME</b></th>
            </tr>
            <tr>
                <td align="center">1</td>
                <td align="center">19AI414</td>
                <td align="center">Fundamentals of Web Application Development</td>
            </tr>
            <tr>
                <td align="center">2</td>
                <td align="center">19AI301</td>
                <td align="center">Python Programming</td>
            </tr>
            <tr>
                <td align="center">3</td>
                <td align="center">19EY708</td>
                <td align="center">Career Development Skills</td>
            </tr>
            <tr>
                <td align="center">4</td>
                <td align="center">19AI302 </td>
                <td align="center">Engineering Design and Modelling</td>
            </tr>
            <tr>
                <td align="center">5</td>
                <td align="center">19MA201</td>
                <td align="center">Calculus and Matrix Algebra</td>
            </tr>
             <tr>
                <td align="center">6</td>
                <td align="center">19EN105</td>
                <td align="center">Public Speaking</td>
            </tr>
            <tr>
                <td align="center">7</td>
                <td align="center">19EE305</td>
                <td align="center">Basic Electrical, Electronics and Measurement Engineering</td>
            </tr>
             <tr>
                <td align="center">8</td>
                <td align="center">ECA-SCOFT-M</td>
                <td align="center">SCOFT Mentor Meet</td>
            </tr>
        </table>
    </body>
</html>


```

## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
