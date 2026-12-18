# Ex08 CAMU Schedule using Bootstrap
## Date: 18/12/2026
# Reference Number : 26012923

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saveetha College Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">

    <style>
        body {
            background: #f3f5fc;
            font-family: 'Segoe UI', sans-serif;
        }

        /* Navbar */
        .navbar {
            background: #e5e5f6;
        }

        .navbar-brand {
            letter-spacing: 1px;
        }

        .nav-link:hover {
            color: #a5b4fc !important;
        }

        /* Header */
        .page-header {
            background: linear-gradient(135deg, #7097f1, #ac79df);
            color: white;
            padding: 35px 20px;
            border-radius: 18px;
            box-shadow: 0 8px 20px rgba(71,118,230,0.2);
        }

       .college-logo {
            height: 120px;
            width: 100%;
            object-fit: contain;
            background: white;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 15px;
        }
        

        .page-header h1 {
            letter-spacing: 2px;
        }

        /* Section Titles */
        .section-title {
            color: #3949ab;
            font-weight: 700;
        }

        /* Cards */
        .custom-card {
            border: none;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.06);
            max-width: 1000px;
            margin: auto;
        }

        /* Table */
        .table th,
        .table td {
            padding: 15px 12px;
            vertical-align: middle;
            white-space: nowrap;
        }

        .table thead th {
            background: #dce5ff;
            color: #263b80;
        }

        .table tbody tr:hover {
            background-color: #eef2ff;
        }

        .day {
            background: #f0f0ff !important;
            color: #3949ab;
            font-weight: bold;
        }

        .free-slot {
            background: #d9f3e6 !important;
            color: #ef8476;
            font-weight: 600;
        }

        .lunch {
            background: #ffe8a3 !important;
            color: #805900;
            font-weight: bold;
            writing-mode: vertical-rl;
            text-orientation: upright;
            letter-spacing: 4px;
            min-width: 50px;
        }

        /* Subject Table */
       .subject-heading {
            background: #24243e !important;
            color: white !important;
            text-align: center;
        }
        /* Footer */
        footer {
            background: #24243e;
            color: white;
            padding: 25px 10px;
            margin-top: 50px;
        }

        .footer-text {
            color: #b8b8d1;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark sticky-top shadow">
        <div class="container">

            <a class="navbar-brand fw-bold" href="#home">
                🎓 MY TIMETABLE
            </a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#menu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="menu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#home">Home</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#timetable">Timetable</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#subjects">Subjects</a>
                    </li>
                </ul>
            </div>

        </div>
    </nav>

    <!-- Main Content -->
    <main class="container my-5" id="home">

        <!-- College Header -->
        <header class="page-header text-center mb-5">

            <img src="logo.png" class="college-logo" alt="Saveetha College Logo">

            <h4 class="fw-bold mb-2">SAVEETHA ENGINEERING COLLEGE</h4>

            <p class="mb-3">Department of Artificial Intelligence and Data Science</p>

            <hr class="w-50 mx-auto">

            <h1 class="fw-bold mt-3">SLOT TIME TABLE</h1>

            <h5 class="mt-3">RITHA PRIYA - 26012923</h5>

            <p class="mb-0 mt-2">
                ✨ Academic Weekly Schedule ✨
            </p>

        </header>

        <!-- Weekly Timetable -->
        <section id="timetable" class="mb-5">

            <h3 class="section-title text-center mb-4">
                📅 Weekly Timetable
            </h3>

            <div class="card custom-card">
                <div class="card-body p-3">

                    <div class="table-responsive">

                        <table class="table table-bordered table-hover text-center mb-0">

                            <thead>
                                <tr>
                                    <th>DAY</th>
                                    <th>8 - 10</th>
                                    <th>10 - 12</th>
                                    <th>12 - 1</th>
                                    <th>1 - 3</th>
                                    <th>3 - 5</th>
                                </tr>
                            </thead>

                            <tbody>

                                <tr>
                                    <th class="day">MONDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>WEB APP</td>
                                    <td rowspan="6" class="lunch">LUNCH</td>
                                    <td>PYTHON</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>

                                <tr>
                                    <th class="day">TUESDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>STATISTICS</td>
                                    <td>ENGLISH</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>

                                <tr>
                                    <th class="day">WEDNESDAY</th>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>MENTOR</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>

                                <tr>
                                    <th class="day">THURSDAY</th>
                                    <td>MACHINE</td>
                                    <td>STATISTICS</td>
                                    <td>ENGLISH</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>

                                <tr>
                                    <th class="day">FRIDAY</th>
                                    <td>MACHINE</td>
                                    <td>PYTHON</td>
                                    <td>C PROGRAM</td>
                                    <td class="free-slot">FREE SLOT</td>
                                </tr>

                                <tr>
                                    <th class="day">SATURDAY</th>
                                    <td>STATISTICS</td>
                                    <td>C PROGRAM</td>
                                    <td class="free-slot">FREE SLOT</td>
                                    <td>WEB APP</td>
                                </tr>

                            </tbody>
                        </table>

                    </div>
                </div>
            </div>
        </section>

        <!-- Subject Details -->
        <section id="subjects">

            <h3 class="section-title text-center mb-4">
                📚 Subject Details
            </h3>

            <div class="card custom-card">
                <div class="card-body p-3">

                    <div class="table-responsive">

                        <table class="table table-bordered table-hover text-center mb-0">

                            <thead>
                                <tr>
                                    <th class="subject-heading">S.NO</th>
                                    <th class="subject-heading">SUBJECT CODE</th>
                                    <th class="subject-heading">SUBJECT NAME</th>
                                </tr>
                            </thead>

                            <tbody>

                                <tr>
                                    <th>1</th>
                                    <td>4S3-1</td>
                                    <td>PYTHON PROGRAMMING</td>
                                </tr>

                                <tr>
                                    <th>2</th>
                                    <td>4V1-2</td>
                                    <td>COMMUNICATION ENGLISH</td>
                                </tr>

                                <tr>
                                    <th>3</th>
                                    <td>4I3-1</td>
                                    <td>INTRODUCTION TO MACHINE LEARNING</td>
                                </tr>

                                <tr>
                                    <th>4</th>
                                    <td>4L1-1</td>
                                    <td>FUNDAMENTALS OF C PROGRAMMING</td>
                                </tr>

                                <tr>
                                    <th>5</th>
                                    <td>4M3-1</td>
                                    <td>STATISTICS AND NUMERICAL METHODS</td>
                                </tr>

                                <tr>
                                    <th>6</th>
                                    <td>6J1-1</td>
                                    <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
                                </tr>

                            </tbody>
                        </table>

                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="text-center">

        <h5 class="fw-bold">🎓 SAVEETHA ENGINEERING COLLEGE</h5>

        <p class="footer-text mb-1">
            Designed using HTML, CSS and Bootstrap 5
        </p>

        <p class="small mb-0">
            &copy; 2026 Student Timetable. All Rights Reserved.
        </p>

    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js></script>

</body>
</html>


```

## OUTPUT:
![alt text](<Screenshot 2026-12-18 224853.png>)
![alt text](<Screenshot 2026-12-18 224944.png>)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
