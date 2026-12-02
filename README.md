# Ex03 Time Table
## Date:02.12.2026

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
'''

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Subject Details</title>

    <style>
        body {
            font-family: "Times New Roman", serif;
            margin: 0;
            padding: 15px;
            background-color: #f5b6c8;
        }

        /* Logo */
        .logo {
            text-align: center;
            margin: 10px auto 20px;
        }

        .logo img {
            height: 100px;
            width: 540px;
            max-width: 95%;
            object-fit: contain;
        }

        /* Outer table container */
        .table-container {
            width: 95%;
            margin: 15px auto;
            padding: 8px;
            border: 7px ridge #777777;
            background-color: #f5b6c8;
            box-sizing: border-box;
        }

        /* Table design */
        table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 8px;
            table-layout: fixed;
        }

        th, td {
            border: 1px solid #b5b5b5;
            height: 38px;
            padding: 5px;
            text-align: center;
            font-size: 19px;
            font-weight: bold;
            color: black;
        }

        /* Heading colors */
        th {
            background-color: #86e98d;
        }

        /* Subject row colors */
        td {
            background-color: #add8e6;
        }

        /* Column widths */
        .serial {
            width: 7%;
        }

        .code {
            width: 14%;
        }

        .subject {
            width: 79%;
        }

        /* Responsive design */
        @media screen and (max-width: 600px) {
            .table-container {
                width: 100%;
                padding: 3px;
            }

            table {
                border-spacing: 4px;
            }

            th, td {
                font-size: 12px;
                padding: 3px;
                height: 35px;
                overflow-wrap: anywhere;
            }
        }
    </style>

</head>

<body>

    <!-- College Logo -->
    <div class="logo">
        <img src="/static/logo.png" alt="College Logo">
    </div>

    <!-- Subject Details Table -->
    <div class="table-container">

        <table>

            <tr>
                <th class="serial">S. No.</th>
                <th class="code">Subject Code</th>
                <th class="subject">Subject Name</th>
            </tr>

            <tr>
                <td>1.</td>
                <td>19AI301</td>
                <td>PYTHON PROGRAMMING(PYTN)</td>
            </tr>

            <tr>
                <td>2.</td>
                <td>19AI302</td>
                <td>ENGINEERING DESIGN AND MODELLING(EDM)</td>
            </tr>

            <tr>
                <td>3.</td>
                <td>19EE305</td>
                <td>BASIC ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</td>
            </tr>

            <tr>
                <td>4.</td>
                <td>19MA201</td>
                <td>CALCULUS AND MATRIX ALGEBRA(MATHS)</td>
            </tr>

            <tr>
                <td>5.</td>
                <td>19CS305</td>
                <td>COMPUTER ARCHITECTURE(CA)</td>
            </tr>

            <tr>
                <td>6.</td>
                <td>19AI414</td>
                <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT(WEB)</td>
            </tr>

            <tr>
                <td>7.</td>
                <td>19EN101</td>
                <td>COMMUNICATIVE ENGLISH(CE)</td>
            </tr>

            <tr>
                <td>8.</td>
                <td>19EY708</td>
                <td>CAREER DEVELOPMENT SKILLS(CDS)</td>
            </tr>

        </table>

    </div>

</body>
</html>

'''
## OUTPUT
![alt text](<Screenshot 2026-12-02 153204.png>)

<img width="1897" height="701" alt="Screenshot 2026-12-02 161201" src="https://github.com/user-attachments/assets/c09755e6-5899-477d-b10a-573e933071f2" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
