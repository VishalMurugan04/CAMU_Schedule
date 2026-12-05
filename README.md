# Ex08 CAMU Schedule using Bootstrap
## Date:05-12-2026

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
        <title>M VISHAL TIME TABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>

            <h2>SLOT TIME TABLE - M VISHAL (26004736) </h2>
            <table class='table'>
                <tr class="bg-primary">
                    <th>DAY/TIME</th>
                    <th>MONDAY</th>
                    <th>TUESDAY</th>
                    <th>WEDNESDAY</th>
                    <th>THURSDAY</th>
                    <th>FRIDAY</th>
                    <th>SATURDAY</th>
                </tr>
                <tr class="bg-warning">
                    <th>8:00-9:29</th>
                    <td>FREE SLOT</td>
                    <td>FCC</td>
                    <td>CA</td>
                    <td>PYTHON</td>
                    <td>FCC</td>
                    <td>PYTHON</td>
                </tr>
                <tr class="bg-success">
                     <th>9:45-11:14</th>
                     <td>PYTHON</td>
                     <td>MATHS</td>
                     <td>FREE SLOT</td>
                     <td>CA</td>
                     <td>FREE SLOT</td>
                     <td>FWAD</td>
                </tr>
                <tr class="bg-info">
                    <th>11:30-12:14</th>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                </tr>
                <tr class="bg-danger">
                    <th>12:15-12:59</th>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                </tr>
                <tr class="secondary">
                    <th>1:15-2:44</th>
                    <td>FREE SLOT</td>
                    <td>MATHS</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FWAD</td>
                    <td>FWAD</td>
                </tr>
                <tr class="bg-primary">
                    <th >3:00-4:29</th>
                    <td>FREE SLOT</td>
                    <td>EDM</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>EDM</td>
                </tr>
            </table>
        </center>
    </body>
</html>
```

## OUTPUT:
![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
