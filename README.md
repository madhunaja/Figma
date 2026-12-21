# Ex08 Event Registration Web Application
## Date: 19/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
## FIRST PAGE
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="SEC-LOGO-WITHOUT-BG" src="img/SEC-LOGO-WITHOUT-BG-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >SEC</div>
<div class="text" ></div>
<div class="div" ></div>
<div class="text-wrapper-2" >USERNAME</div>
<div class="text-wrapper-3" >PASSWORD</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-4" >LOGIN</div>
<p class="new-user-clickhere" ><span class="span" ><br/>new user --&gt; </span>
<span class="text-wrapper-5" >clickhere<br/></span>
<span class="span" ></span></p>
<div class="text-wrapper-6" >forgot password</div></div>
</body>
</html>
```
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}
```
```
.android-compact {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .SEC-LOGO-WITHOUT-BG {
  position: absolute;
  top: 25px;
  left: 0;
  width: 412px;
  height: 149px;
  aspect-ratio: 2.76;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 387px;
  left: 38px;
  width: 309px;
  height: 55px;
  background-color: #d9d9d9;
  border-radius: 100px;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 25px;
  left: 143px;
  width: 311px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text {
  position: absolute;
  top: 670px;
  left: 67px;
  width: 139px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .div {
  position: absolute;
  top: 528px;
  left: 38px;
  width: 309px;
  height: 55px;
  background-color: #d9d9d9;
  border-radius: 100px;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 346px;
  left: 49px;
  width: 240px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 487px;
  left: 49px;
  width: 240px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 699px;
  left: 119px;
  width: 148px;
  height: 48px;
  background-color: #68bbff;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 703px;
  left: 143px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .new-user-clickhere {
  position: absolute;
  top: 747px;
  left: 125px;
  width: 265px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: transparent;
  font-size: 13px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .span {
  color: #000000;
}

.android-compact .text-wrapper-5 {
  color: #68bbff;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 795px;
  left: 137px;
  width: 111px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #68bbff;
  font-size: 13px;
  letter-spacing: 0;
  line-height: normal;
}


Preview
```
## SECOND PAGE
```
   <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="SEC-tech-fest-event" ><img class="robotic-arm" src="img/robotic-arm-background.png" />
<div class="SEC-event-header" ><div class="SEC-brand" ><div class="SEC-logo-crop" ></div>
<div class="text-wrapper" >SEC</div></div></div>
<div class="event-overview" ><div class="div" >TECH FEST ’27</div>
<div class="event-date-and-venue" ><div class="text-wrapper-2" >20 February 2027</div>
<p class="text-wrapper-3" >10 AM – 4 PM</p>
<div class="text-wrapper-3" >SEC Main Auditorium</div></div>
<button class="register-button" ><div class="text-wrapper-4" >REGISTER</div></button></div></div>
</body>
</html>
```
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
```
```
.SEC-tech-fest-event {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  align-items: flex-start;
  position: relative;
  background-color: #ffffff;
}

.SEC-tech-fest-event .robotic-arm {
  position: absolute;
  width: 100%;
  left: 0;
  bottom: 0;
  height: 286px;
  object-fit: cover;
}

.SEC-tech-fest-event .SEC-event-header {
  display: flex;
  height: 128px;
  align-items: center;
  padding: 0px 24px 0px 31px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.SEC-tech-fest-event .SEC-brand {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.SEC-tech-fest-event .SEC-logo-crop {
  position: relative;
  width: 63px;
  height: 63px;
  background-image: url(./img/SEC-crest.png);
  background-size: cover;
  background-position: 50% 50%;
}

.SEC-tech-fest-event .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 57px;
  letter-spacing: 0;
  line-height: normal;
}

.SEC-tech-fest-event .event-overview {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 22px;
  padding: 125px 38px 24px;
  position: relative;
  flex: 1;
  align-self: stretch;
  width: 100%;
  flex-grow: 1;
}

.SEC-tech-fest-event .div {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.SEC-tech-fest-event .event-date-and-venue {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
  position: relative;
  flex: 0 0 auto;
}

.SEC-tech-fest-event .text-wrapper-2 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.SEC-tech-fest-event .text-wrapper-3 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.SEC-tech-fest-event .register-button {
  all: unset;
  box-sizing: border-box;
  display: flex;
  width: 146px;
  height: 46px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
  background-color: #68bbff;
}

.SEC-tech-fest-event .text-wrapper-4 {
  position: relative;
  width: fit-content;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 21px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```
# THIRD PAGE
```
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="SEC-tech-fest">
      <img class="mechanical-keyboard" src="img/mechanical-keyboard-background.png" />
      <div class="SEC-event-header">
        <div class="SEC-brand">
          <div class="SEC-logo-crop"></div>
          <div class="text-wrapper">SEC</div>
        </div>
      </div>
      <div class="attendee-details">
        <div class="div">REGISTER</div>
        <div class="attendee-form-fields">
          <div class="div-2">
            <div class="text-wrapper-2">NAME</div>
            <div class="div-3"></div>
          </div>
          <div class="div-2">
            <div class="text-wrapper-2">COLLEGE EMAIL</div>
            <div class="div-3"></div>
          </div>
        </div>
        <div class="submit-registration">
          <div class="text-wrapper-3">SUBMIT</div>
        </div>
      </div>
    </div>
  </body>
</html>
```
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}
```
```
.SEC-tech-fest {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  align-items: flex-start;
  position: relative;
  background-color: #ffffff;
}

.SEC-tech-fest .mechanical-keyboard {
  position: absolute;
  width: 100%;
  left: 0;
  bottom: 0;
  height: 286px;
  object-fit: cover;
}

.SEC-tech-fest .SEC-event-header {
  display: flex;
  height: 128px;
  align-items: center;
  padding: 0px 24px 0px 31px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.SEC-tech-fest .SEC-brand {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.SEC-tech-fest .SEC-logo-crop {
  position: relative;
  width: 63px;
  height: 63px;
  background-image: url(./img/SEC-crest.png);
  background-size: cover;
  background-position: 50% 50%;
}

.SEC-tech-fest .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 57px;
  letter-spacing: 0;
  line-height: normal;
}

.SEC-tech-fest .attendee-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 28px;
  padding: 104px 38px 24px;
  position: relative;
  flex: 1;
  align-self: stretch;
  width: 100%;
  flex-grow: 1;
}

.SEC-tech-fest .div {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.SEC-tech-fest .attendee-form-fields {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 25px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.SEC-tech-fest .div-2 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.SEC-tech-fest .text-wrapper-2 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 23px;
  letter-spacing: 0;
  line-height: normal;
}

.SEC-tech-fest .div-3 {
  position: relative;
  width: 309px;
  height: 53px;
  background-color: #d9d9d9;
  border-radius: 100px;
}

.SEC-tech-fest .submit-registration {
  display: flex;
  width: 146px;
  height: 46px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
  background-color: #68bbff;
}

.SEC-tech-fest .text-wrapper-3 {
  position: relative;
  width: fit-content;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 21px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
```


## OUTPUT:

<img width="1606" height="761" alt="image" src="https://github.com/user-attachments/assets/db633431-ffb6-4105-91eb-a34368cdb41e" />

<img width="1592" height="752" alt="image" src="https://github.com/user-attachments/assets/79f6c2ba-15d1-4a1b-828a-5266c27ca0fb" />

<img width="1590" height="761" alt="image" src="https://github.com/user-attachments/assets/2806424f-555e-46f4-a261-f037a685c0c4" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
