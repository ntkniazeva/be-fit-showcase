# Be Fit

[**Download APK · Android 8.0+**](https://github.com/ntkniazeva/be-fit-showcase/releases/download/v0.2.30/BeFit-0.2.30.apk)

An Android diary for tracking weight, steps, and calorie intake, with an interface inspired by the Flemish art collection of the Alte Pinakothek in Munich.

Be Fit helps you track weight changes, log meals, and record your daily walking activity. Paintings from the Bayerische Staatsgemäldesammlungen collection provide the backgrounds, while translucent panels keep the artwork visible. Each theme can be adjusted to suit your preferences.

## Features and How They Work

### Goals

Enter your weight, height, age, sex, and activity level, then choose your target weight and date. Tap **Calculate**, then **Save**, to set your daily calorie target and planned weekly weight change.

Tap the arrow next to the weight on the **Goal** screen to see your actual average weekly weight change since your first measurement:

<p align="center">
<strong>Average weekly weight change (kg/week)</strong><br>
(Latest weight − First weight) × 7 ÷ Days between measurements
</p>

Use your first and latest recorded weights in kilograms and the number of days between those measurements. A negative value indicates weight loss; a positive value indicates weight gain.

### Weight

Log your weight, review previous measurements, and follow your progress toward your goal on the chart.

### Steps

Tap **Sensor** and grant Be Fit permission to access **Physical activity**. You can also enable this permission in your phone's settings: **Settings → Apps → Be Fit → Permissions → Physical activity → Allow**. The app then counts steps automatically using your phone's step sensor. You can also enter step counts manually.

Be Fit estimates the calories burned by walking from your step count, height, and weight:

<p align="center">
<strong>Estimated step length (cm)</strong><br>
Height (cm) × 0.413
</p>

<p align="center">
<strong>Estimated distance (km)</strong><br>
Steps × Height (cm) × 0.413 ÷ 100,000
</p>

<p align="center">
<strong>Estimated walking calories (kcal)</strong><br>
Distance (km) × Weight (kg) × 0.5
</p>

The factor **0.5 kcal per kg per km** is an approximate estimate of the **additional energy used for walking on level ground, above resting energy expenditure**. For example, a person weighing 70 kg walking 1 km would use about **35 active kcal** according to this estimate.

This value can be derived from the horizontal component of the [ACSM walking equation](https://pmc.ncbi.nlm.nih.gov/articles/PMC7896743/): an oxygen cost of 0.1 mL per kg per metre, converted using approximately [5 kcal per litre of oxygen](https://sites.google.com/site/compendiumofphysicalactivities/help/unit-conversions), gives **0.5 kcal per kg per km**. Be Fit uses this fixed coefficient as a simplified estimate; it does not adjust for walking speed, incline, terrain, or carried loads.

Calories burned by walking automatically increase your daily calorie allowance in **Food**.

### Food

Keep a meal diary and track the calories you consume and how many calories remain for the day:

<p align="center">
<strong>Remaining calories</strong><br>
Daily target + Walking calories − Calories eaten
</p>

Enter meals manually or use the optional AI input. AI input connects through your own ChatGPT account, requires an internet connection, and counts toward your Work/Codex usage limits.

## Four Art Themes

<table width="100%">
  <tr>
    <th align="left" width="260">Theme</th>
    <th align="left" width="640">Artists</th>
  </tr>
  <tr>
    <td valign="top">Baroque</td>
    <td>Peter Paul Rubens, Jan Wildens</td>
  </tr>
  <tr>
    <td valign="top">Floral Atlas</td>
    <td>Jacob Melchior van Herck, Franz de Hamilton, Frans Snyders, Daniel Seghers</td>
  </tr>
  <tr>
    <td valign="top">Northern Light</td>
    <td>Pieter Bruegel the Elder, Jan Brueghel the Elder, Paul de Vos</td>
  </tr>
  <tr>
    <td valign="top">Flemish Everyday Life</td>
    <td>Adriaen Brouwer, Frans Snyders, David Teniers the Younger</td>
  </tr>
</table>

Each theme gives the four app screens their own paintings. In **Settings**, adjust the background position and zoom to choose the framing you prefer. Translucent panels keep the artwork visible as you use the app.

## Languages

Russian · English · German · French · Italian · Spanish

## Screenshots and Demo

<table width="100%">
  <tr>
    <th width="25%" align="center">Weight</th>
    <th width="25%" align="center">Food</th>
    <th width="25%" align="center">Steps</th>
    <th width="25%" align="center">Goal</th>
  </tr>
  <tr>
    <td width="25%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Weight-Garden.png" width="180" height="400" alt="Be Fit — Weight screen with the Garden background"></td>
    <td width="25%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Food-Baroque.png" width="180" height="400" alt="Be Fit — Food screen with the Baroque background"></td>
    <td width="25%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Steps-Baroque.png" width="180" height="400" alt="Be Fit — Steps screen with the Baroque background"></td>
    <td width="25%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Goal-Garden.png" width="180" height="400" alt="Be Fit — Goal screen with the Garden background"></td>
  </tr>
  <tr>
    <td align="center" valign="top"><sub>Jacob&nbsp;Melchior&nbsp;van&nbsp;Herck<br><a href="https://www.sammlung.pinakothek.de/en/artwork/2mxqBy7L8b">Flowers&nbsp;in&nbsp;a&nbsp;Vase&nbsp;with&nbsp;Handles</a></sub></td>
    <td align="center" valign="top"><sub>Peter&nbsp;Paul&nbsp;Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/0vxon1v42V">Two&nbsp;Satyrs</a></sub></td>
    <td align="center" valign="top"><sub>Peter&nbsp;Paul&nbsp;Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/ma4dqj6xrO">St&nbsp;Christopher</a></sub></td>
    <td align="center" valign="top"><sub>Daniel&nbsp;Seghers<br><a href="https://www.sammlung.pinakothek.de/en/artwork/y7GE6904PV">Holy&nbsp;Family&nbsp;with&nbsp;Floral&nbsp;Wreath</a></sub></td>
  </tr>
</table>

### Video Demo

<div align="center">

https://github.com/user-attachments/assets/5e298a56-ce0b-4ce6-a22c-aae54295c33c

</div>

### Artwork Credits

Digital reproductions © [Bayerische Staatsgemäldesammlungen](https://www.sammlung.pinakothek.de/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Backgrounds are scaled for display. Credits for all paintings used in the app are available in **Settings**.

## Data and AI Connection

Your diary is stored on your phone. Meal descriptions and attached photos are sent to the connected service when you tap **Send**.

## About the Project

Be Fit is an independent project for Android 8.0 and later, currently under development.

This repository showcases the app through its description, screenshots, and demo video. The source code remains private.

The latest version is available in [Releases](https://github.com/ntkniazeva/be-fit-showcase/releases). Download the APK and follow the installation prompts on your phone. To update the app, install the new APK over the existing version.
