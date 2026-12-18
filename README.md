# Ex.06 Book Front Cover Page Design
## Date:17.12.2026
## NAME: DHARSHA.S
## REFERENCE.NO: 26014588

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Cover</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #ddd5c8;
            font-family: Georgia, serif;
        }

        .cover {
            width: 380px;
            height: 540px;
            background: #4b202b;
            position: relative;
            text-align: center;
            color: #e8c995;
            padding: 30px;
            overflow: hidden;
            box-shadow: 12px 15px 25px #777;
        }

        .frame {
            position: absolute;
            inset: 13px;
            border: 1px solid #c8a66b;
            pointer-events: none;
        }

        .inner {
            position: absolute;
            inset: 21px;
            border: 1px solid #c8a66b;
            pointer-events: none;
        }

        .top {
            margin-top: 25px;
            font-size: 12px;
            letter-spacing: 4px;
        }

        .moon {
            margin-top: 30px;
            font-size: 65px;
            color: #e8c995;
        }

        h1 {
            font-size: 43px;
            font-weight: normal;
            line-height: 1.2;
            letter-spacing: 2px;
            margin: 20px 0 12px;
        }

        .subtitle {
            font-size: 13px;
            letter-spacing: 2px;
            font-style: italic;
        }

        .ornament {
            font-size: 27px;
            margin-top: 22px;
        }

        .flower {
            position: absolute;
            bottom: 75px;
            font-size: 36px;
            opacity: 0.65;
        }

        .f1 {
            left: 35px;
            transform: rotate(-25deg);
        }

        .f2 {
            right: 35px;
            transform: rotate(25deg);
        }

        .bottom {
            position: absolute;
            bottom: 35px;
            left: 0;
            right: 0;
            font-size: 11px;
            letter-spacing: 5px;
            z-index: 2;
        }
    </style>
</head>

<body>

    <div class="cover">

        <div class="frame"></div>
        <div class="inner"></div>

        <div class="top">
            ✦ THE COLLECTOR'S EDITION ✦
        </div>

        <div class="moon">☾</div>

        <h1>
            THE<br>
            SILENT<br>
            HOURS
        </h1>

        <div class="subtitle">
            A story in forgotten pages
        </div>

        <div class="ornament">
            ─── ❖ ───
        </div>

        <div class="flower f1">✿</div>
        <div class="flower f2">✿</div>

        <div class="bottom">
            EST. MMXXVI
        </div>

    </div>

</body>
</html>
~~

## OUTPUT:
## <img width="1886" height="878" alt="image" src="https://github.com/user-attachments/assets/afcb32cc-594b-40bd-a9c4-895954b2643f" />

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
