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
----

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">CAMU Schedule</a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">

        

        <!-- Timetable Heading -->
        <h2 class="text-center text-primary">
            SLOT TIMETABLE - NIRUDHI A
        </h2>

        <br>

        <!-- Main Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr>
                    <th class="bg-primary">DAY / TIME</th>
                    <th class="bg-primary">8:00 TO 9:30</th>
                    <th class="bg-primary">9:45 TO 11:15</th>
                    <th class="bg-primary">11:30 TO 12:15</th>
                    <th class="bg-primary">12:30 TO 1:00</th>
                    <th class="bg-primary">1:15 TO 2:45</th>
                    <th class="bg-primary">3:00 TO 4:30</th>
                </tr>

                <tr>
                    <th class="bg-warning">MONDAY</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>DE</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-info">MENTOR MEET</td>
                    <td class="bg-danger">FREE</td>
                    <td>FWAD</td>
                </tr>

                <tr>
                    <th class="bg-warning">TUESDAY</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-info">MENTOR MEET</td>
                    <td>EMPD</td>
                    <td class="bg-danger">FREE SLOT</td>
                </tr>

                <tr>
                    <th class="bg-warning">WEDNESDAY</th>
                    <td>FWAD</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-info">MENTOR MEET</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>PP</td>
                </tr>

                <tr>
                    <th class="bg-warning">THURSDAY</th>
                    <td>DE</td>
                    <td>PS</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-info">MENTOR MEET</td>
                    <td>EDM</td>
                    <td>EMPD</td>
                </tr>

                <tr>
                    <th class="bg-warning">FRIDAY</th>
                    <td>FWAD</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-info">MENTOR MEET</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>PP</td>
                </tr>

                <tr>
                    <th class="bg-warning">SATURDAY</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>EDM</td>
                    <td class="bg-success">LUNCH</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>PS</td>
                    <td>PP</td>
                </tr>

            </table>

        </div>

        <br>

        <!-- Subject Details -->
        <h2 class="text-center text-primary">
            SUBJECT DETAILS
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr>
                    <th class="bg-primary">S.NO</th>
                    <th class="bg-primary">SUBJECT CODE</th>
                    <th class="bg-primary">SUBJECT NAME</th>
                </tr>

                <tr>
                    <td class="bg-warning">1.</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (FWAD)</td>
                </tr>

                <tr>
                    <td class="bg-warning">2.</td>
                    <td>19AI301</td>
                    <td>Python Programming (PP)</td>
                </tr>

                <tr>
                    <td class="bg-warning">3.</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modelling (EDM)</td>
                </tr>

                <tr>
                    <td class="bg-warning">4.</td>
                    <td>SH1105</td>
                    <td>Public Speaking (PS)</td>
                </tr>

                <tr>
                    <td class="bg-warning">5.</td>
                    <td>19EE404</td>
                    <td>Digital Electronics (DE)</td>
                </tr>

                <tr>
                    <td class="bg-warning">6.</td>
                    <td>19AI303</td>
                    <td>Engineering Mechanical Product Development (EMPD)</td>
                </tr>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="navbar-inverse text-center" style="padding:15px;">
        <p class="text-muted">
            Designed by Rajarajeswari | B.Tech Artificial Intelligence and Machine Learning
        </p>
    </footer>

</body>
</html>

----

## OUTPUT:


<img width="1672" height="941" alt="Nirudhi A Academic Timetable" src="https://github.com/user-attachments/assets/9a04a5ee-03c4-4709-827a-5da658fd332e" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
