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

The factor **0.5 kcal per kg per km** approximates the energy used for walking on level ground above resting energy expenditure. It is derived from the horizontal component of the [ACSM walking equation](https://pmc.ncbi.nlm.nih.gov/articles/PMC7896743/), using approximately [5 kcal per litre of oxygen](https://sites.google.com/site/compendiumofphysicalactivities/help/unit-conversions).

Calories burned by walking automatically increase your daily calorie allowance in **Food**.

### Food

Keep a meal diary and track the calories you consume and how many calories remain for the day:

<p align="center">
<strong>Remaining calories</strong><br>
Daily target + Walking calories − Calories eaten
</p>

Enter meals manually, or let **ChatGPT estimate calories, ingredients, and portion sizes** from a meal description (typed or dictated with your keyboard) or a photo. Review and edit the estimate before saving. The upcoming camera mode will also let you show your food and tap **Calculate**; Be Fit will automatically select suitable frames for ChatGPT to analyse. AI features use your own ChatGPT account, require an internet connection, and count toward your Work/Codex usage limits.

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
    <th width="50%" align="center">Weight</th>
    <th width="50%" align="center">Food</th>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Weight-Garden.png" width="130" height="289" alt="Be Fit — Weight screen"></td>
    <td width="50%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Food-Baroque.png" width="130" height="289" alt="Be Fit — Food screen"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><sub>Jacob Melchior van Herck<br><a href="https://www.sammlung.pinakothek.de/en/artwork/2mxqBy7L8b">Flowers in a Vase with Handles</a></sub></td>
    <td width="50%" align="center" valign="top"><sub>Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/0vxon1v42V">Two Satyrs</a></sub></td>
  </tr>
  <tr>
    <th width="50%" align="center">Steps</th>
    <th width="50%" align="center">Goal</th>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Steps-Baroque.png" width="130" height="289" alt="Be Fit — Steps screen"></td>
    <td width="50%" align="center" valign="top"><img src="screenshots_%26_videos/BeFit-Goal-Garden.png" width="130" height="289" alt="Be Fit — Goal screen"></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><sub>Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/ma4dqj6xrO">St Christopher</a></sub></td>
    <td width="50%" align="center" valign="top"><sub>Daniel Seghers<br><a href="https://www.sammlung.pinakothek.de/en/artwork/y7GE6904PV">Holy Family with Floral Wreath</a></sub></td>
  </tr>
</table>

### Video Demo

<p align="center">
  <a href="https://youtube.com/shorts/XtZNzElhbpE">
    <img src="screenshots_%26_videos/BeFit-Demo-Cover.jpg" width="260" alt="Watch the Be Fit demo on YouTube">
  </a>
</p>

[**▶ Watch on YouTube**](https://youtube.com/shorts/XtZNzElhbpE) · [Download MP4 · 8.7 MB](https://github.com/ntkniazeva/be-fit-showcase/raw/refs/heads/main/screenshots_%26_videos/Be%20Fit.mp4)

### Artwork Credits

Digital reproductions © [Bayerische Staatsgemäldesammlungen](https://www.sammlung.pinakothek.de/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Backgrounds are scaled for display. Credits for all paintings used in the app are available in **Settings**.

## Data and AI Connection

Your diary is stored on your phone. Meal descriptions and attached photos are sent to the connected service when you tap **Send**.

## About the Project

Be Fit is an independent project for Android 8.0 and later, currently under development.

This repository showcases the app through its description, screenshots, and demo video. The source code remains private.

The latest version is available in [Releases](https://github.com/ntkniazeva/be-fit-showcase/releases). Download the APK and follow the installation prompts on your phone. To update the app, install the new APK over the existing version.
