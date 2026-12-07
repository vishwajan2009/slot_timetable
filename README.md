# Ex02 Time Table
## Date:07/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
        }

        table {
            margin: auto;
            border-collapse: collapse;
            width: 95%;
        }

        th, td {
            border: 2px solid black;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: yellow;
        }

        td {
            background-color: cyan;
        }

        .time {
            background-color: yellow;
        }

        .free {
            background-color: lightgray;
        }

        .lunch {
            background-color: orange;
        }

        .subjects {
            background-color: white;
        }

        h2, h3 {
            text-align: center;
        }
    </style>
</head>

<body>

    <center>
        <img src="/static/logo.png" height="100" width="300">
    </center>

    <br>

    <h2>SAVEETHA ENGINEERING COLLEGE</h2>

    <h3>SLOT TIME TABLE</h3>

    <h3>VISHWA K (26010719)</h3>

    <table>
        <tr>
            <th>Day/Time</th>
            <th>Sunday</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th class="time">8-10 AM</th>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td>FWAD</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>FWAD</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <th class="time">10 AM-12 PM</th>
            <td class="free">FREE SLOT</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>PYTHON PROGRAMMING</td>
            <td class="free">FREE SLOT</td>
            <td>PYTHON PROGRAMMING</td>
            <td class="free">FREE SLOT</td>
            <td>PYTHON PROGRAMMING</td>
        </tr>

        <tr>
            <th class="time">12-1 PM</th>
            <td class="lunch" colspan="7">LUNCH BREAK</td>
        </tr>

        <tr>
            <th class="time">1-3 PM</th>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>MENTOR MEET</td>
            <td>CAREER DEVELOPMENT SKILLS</td>
            <td class="free">FREE SLOT</td>
            <td>COMMUNICATIVE ENGLISH</td>
        </tr>

        <tr>
            <th class="time">3-5 PM</th>
            <td class="free">FREE SLOT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td class="free">FREE SLOT</td>
            <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>
    </table>

    <br>

    <h3>SUBJECT DETAILS</h3>

    <table>
        <tr>
            <th>S.No</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td class="subjects">1</td>
            <td class="subjects">Calculus and Matrix Algebra</td>
        </tr>

        <tr>
            <td class="subjects">2</td>
            <td class="subjects">Python Programming</td>
        </tr>

        <tr>
            <td class="subjects">3</td>
            <td class="subjects">Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td class="subjects">4</td>
            <td class="subjects">Mentor Meet</td>
        </tr>

        <tr>
            <td class="subjects">5</td>
            <td class="subjects">Career Development Skills</td>
        </tr>

        <tr>
            <td class="subjects">6</td>
            <td class="subjects">Communicative English</td>
        </tr>

        <tr>
            <td class="subjects">7</td>
            <td class="subjects">Engineering Mechanics and Product Development</td>
        </tr>

        <tr>
            <td class="subjects">8</td>
            <td class="subjects">Engineering Design and Modelling</td>
        </tr>

    </table>

</body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-07 221909.png>)
![alt text](<Screenshot 2026-12-07 221938.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

