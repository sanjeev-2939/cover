# Ex.06 Book Front Cover Page Design
## Date: 05-12-20226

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
```

<!DOCTYPE html>
<html>
<head>
    <title>Book Front Cover</title>

    <style>
        body {
            background-color: #e6e6e6;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .cover {
            width: 350px;
            height: 500px;
            background: linear-gradient(135deg, #101c35, #245b75);
            color: white;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
            border: 5px solid #d4af37;
            box-shadow: 5px 5px 15px gray;
        }

        .cover h3 {
            color: #d4af37;
            letter-spacing: 4px;
            margin-top: 35px;
        }

        .cover h1 {
            font-size: 38px;
            margin-top: 65px;
            text-transform: uppercase;
        }

        .cover p {
            font-size: 16px;
            letter-spacing: 2px;
        }

        .design {
            font-size: 65px;
            margin-top: 25px;
            color: #d4af37;
        }

        .author {
            margin-top: 65px;
            font-size: 18px;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="cover">

        <h3>THE KNOWLEDGE SERIES</h3>

        <h1>The Art of Design</h1>

        <p>CREATIVITY • INNOVATION • IDEAS</p>

        <div class="design">✦</div>

        <p>Discover Your Creative World</p>

        <div class="author">
            BY SANJEEV
        </div>

    </div>

</body>
</html>
```
## OUTPUT:
![alt text](image.png)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
