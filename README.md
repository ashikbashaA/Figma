# Ex08 Event Registration Web Application
## Date:18/12/2026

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
```
Home page:

index.html:
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="home-page">
      <div class="rectangle"></div>
      <div class="text-wrapper">SPORTS DAY EVENT</div>
      <img class="SEC-logo" src="img/SEC-logo-1-1.png" />
      <div class="div">LOGIN</div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper-2">REGISTER</div>
      <img class="SAVEETHA-ENGINEERING" src="img/SAVEETHA-ENGINEERING-COLLEGE.png" />
    </div>
  </body>
</html>

global.css:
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css:
.home-page {
  background-color: #ddd596;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.home-page .rectangle {
  top: 665px;
  left: calc(50.00% - 100px);
  width: 200px;
  background-color: #2a130e;
  border-color: #db9c9c;
  position: absolute;
  height: 70px;
  border: 5px solid;
}

.home-page .text-wrapper {
  position: absolute;
  top: 170px;
  left: 33px;
  width: 386px;
  text-shadow: 0px 4px 4px #00000080;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #1329f1;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.home-page .SEC-logo {
  position: absolute;
  top: 214px;
  left: 33px;
  width: 407px;
  height: 612px;
  aspect-ratio: 0.73;
}

.home-page .div {
  position: absolute;
  top: 678px;
  left: calc(50.00% - 100px);
  width: 212px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #f61a1a;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.home-page .rectangle-2 {
  top: 756px;
  left: calc(50.00% - 144px);
  width: 300px;
  background-color: #1e231a;
  border-color: #8bef4d;
  position: absolute;
  height: 70px;
  border: 5px solid;
}

.home-page .text-wrapper-2 {
  position: absolute;
  top: 770px;
  left: calc(50.00% - 103px);
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #6ec538;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.home-page .SAVEETHA-ENGINEERING {
  position: absolute;
  top: 63px;
  left: 30px;
  width: 396px;
  height: 73px;
}

Event page:

index.html:
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="events-page">
      <div class="text-wrapper">Sports Day Events</div>
      <div class="CRICKET-BADMINTON">
        #CRICKET<br />#BADMINTON<br />#VOLLEY BALL<br />#100 MTS<br />#200MTS<br />#400MTS<br />#4-100 RELAY
      </div>
    </div>
  </body>
</html>

global.css:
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Intel One Mono-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Intel One Mono-Bold";
  src: local("Intel One Mono-Bold");
}

style.html:
.events-page {
  background-color: #e18eea;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.events-page .text-wrapper {
  position: absolute;
  top: 79px;
  left: 40px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-shadow: 0px 4px 4px #00000040;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #f31a49;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.events-page .CRICKET-BADMINTON {
  position: absolute;
  top: calc(50.00% - 277px);
  left: 40px;
  font-family: "Intel One Mono-Bold", Helvetica;
  font-weight: 700;
  color: #ce15b2;
  font-size: 36px;
  letter-spacing: 7.2px;
  line-height: 75px;
}

Registration page:

index..html:
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="registration-page">
      <div class="text-wrapper">Event Registration Form</div>
      <div class="rectangle"></div>
      <div class="div"></div>
      <div class="text-wrapper-2">Register Number</div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper-3">Full Name</div>
      <div class="text-wrapper-4">Events to Register</div>
      <div class="rectangle-3"></div>
      <div class="text-wrapper-5">REGISTER</div>
    </div>
  </body>
</html>

global.css:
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css:
.registration-page {
  background-color: #82f6a1;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.registration-page .text-wrapper {
  position: absolute;
  top: 61px;
  left: 32px;
  text-shadow: 0px 4px 4px #00000080;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #a329c1;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.registration-page .rectangle {
  position: absolute;
  top: 186px;
  left: 39px;
  width: 300px;
  height: 50px;
  background-color: #ffffff;
}

.registration-page .div {
  position: absolute;
  top: 265px;
  left: 39px;
  width: 300px;
  height: 50px;
  background-color: #ffffff;
}

.registration-page .text-wrapper-2 {
  position: absolute;
  top: 275px;
  left: 57px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.registration-page .rectangle-2 {
  position: absolute;
  top: 347px;
  left: 38px;
  width: 300px;
  height: 50px;
  background-color: #ffffff;
}

.registration-page .text-wrapper-3 {
  position: absolute;
  top: 196px;
  left: 58px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.registration-page .text-wrapper-4 {
  position: absolute;
  top: 365px;
  left: 58px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.registration-page .rectangle-3 {
  position: absolute;
  top: 602px;
  left: calc(50.00% - 178px);
  width: 348px;
  height: 140px;
  background-color: #0b0e0e;
  border: 5px solid;
  border-color: #f9dd41;
}

.registration-page .text-wrapper-5 {
  position: absolute;
  top: 644px;
  left: calc(50.00% - 142px);
  width: 276px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #dfce31;
  font-size: 48px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

Contact page:

index.html:
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="contact-page">
      <div class="text-wrapper">Thank You</div>
      <p class="we-are-all-eagerly">
        We are all eagerly waiting <br />for your participation <br />in the sports events
      </p>
      <div class="div">Contact us</div>
      <div class="email-id">
        Email-Id<br />ashiqbashastudent@saveetha.ac.in<br /><br />Phone no.<br />9999999999
      </div>
    </div>
  </body>
</html>

global.css:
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css:
.contact-page {
  background-color: #d5689d;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  display: flex;
  flex-direction: column;
}

.contact-page .text-wrapper {
  margin-left: 116px;
  width: 207px;
  height: 48px;
  margin-top: 68px;
  text-shadow: 0px 4px 4px #00000040;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #63fb22;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.contact-page .we-are-all-eagerly {
  margin-left: -3px;
  height: 212px;
  width: 323px;
  align-self: center;
  margin-top: 48px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #2b2424;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.contact-page .div {
  margin-left: 109px;
  width: 214px;
  height: 48px;
  margin-top: 242px;
  text-shadow: 0px 4px 4px #00000080;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #eb0d54;
  font-size: 40px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.contact-page .email-id {
  margin-left: 31px;
  width: 378px;
  height: 234px;
  margin-top: 39px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #262d26;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```


## OUTPUT:

<img width="1035" height="580" alt="WhatsApp Image 2026-12-18 at 11 26 01 AM" src="https://github.com/user-attachments/assets/2b24f4fe-8ba4-46d9-95ca-2ef484a63132" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
