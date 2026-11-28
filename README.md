# Be Fit

[**Download APK · Android 8.0+**](https://github.com/ntkniazeva/be-fit-showcase/releases/download/v0.2.30/BeFit-0.2.30.apk)

An Android diary for tracking weight, steps, and calorie intake, with an interface inspired by the Flemish art collection of the Alte Pinakothek in Munich.

Be Fit helps you track weight changes, log meals, and keep a record of your daily walking. Flemish paintings from the Bayerische Staatsgemäldesammlungen collection form the backgrounds, while translucent panels keep the artwork visible. Each theme can be adjusted to suit your preferences.

## Features and How They Work

1. **Goal.** Enter your weight, height, age, sex, and activity level, then choose your target weight and date. Tap **Calculate** and **Save** to set your daily calorie target and planned weekly weight change. Track your weekly average weight change clicking on the arrow next to weight with the following formula:

  **Average weekly weight change (kg/week) = (Latest recorded weight − First recorded weight) / Days between those measurements × 7**

2. **Steps.** Tap **Sensor** and allow access to **Physical activity** for Be Fit App. You can alsot grant access through **Settings → Apps → Be Fit → Permissions → Physical activity → Allow.** The app then counts steps automatically using your phone's step sensor. Step counts can also be entered manually.

Be Fit estimates calories burned by walking from your step count, weight, and height using the following formulas:

  **Estimated step length (cm) = Height (cm) × 0.413**
  **Estimated distance (km) = Steps × Height (cm) × 0.413 ÷ 100,000**
  **Estimated walking calories (kcal) = Distance (km) × Weight (kg) × 0.5**

Burned calories automatically increase your daily allowance in **Food**.
AI input is optional, connects through your own ChatGPT account, requires an internet connection, and spends your Work/Codex limits.

3. **Food.** Keep a meal diary and track calories consumed and your remaining daily allowance estimated by formula:

   **Remaining calories = daily allowance + burned calories − calories eaten.**

4. **Weight** Log measurements daily, view your history, and follow a line toward your goal weight. 

## Four Art Themes

|    Theme    |    Artists    |
|    ---    |    ---    |
|    Baroque    | Peter Paul Rubens, Jan Wildens    |
|    Floral Atlas   | Jacob Melchior van Herck, Franz de Hamilton, Frans Snyders, Daniel Seghers    |
|    Northern Light    | Pieter Bruegel the Elder, Jan Brueghel the Elder, Paul de Vos    |
|    Flemish Everyday Life    | Adriaen Brouwer, Frans Snyders, David Teniers the Younger    |

Each of the four app screens has its own painting of a particular theme. In settings, adjust the background’s position and zoom to choose the framing you prefer. Translucent panels let the artwork remain part of the experience.

## Languages

Russian · English · German · French · Italian · Spanish

## Screenshots and Demo

<table>
  <tr>
    <th>Weight</th>
    <th>Food</th>
    <th>Steps</th>
    <th>Goal</th>
  </tr>
  <tr>
    <td><img src="screenshots/BeFit-Weight-Garden.png" width="220" alt="Be Fit — Weight"></td>
    <td><img src="screenshots/BeFit-Food-Baroque.png" width="220" alt="Be Fit — Food"></td>
    <td><img src="screenshots/BeFit-Steps-Baroque.png" width="220" alt="Be Fit — Steps"></td>
    <td><img src="screenshots/BeFit-Goal-Garden.png" width="220" alt="Be Fit — Goal"></td>
  </tr>
  <tr>
    <td align="center" valign="top">Jacob Melchior van Herck<br><a href="https://www.sammlung.pinakothek.de/en/artwork/2mxqBy7L8b"><em>Flowers in a Vase with Handles</em></a></td>
    <td align="center" valign="top">Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/0vxon1v42V"><em>Two Satyrs</em></a></td>
    <td align="center" valign="top">Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/ma4dqj6xrO"><em>St Christopher</em></a></td>
    <td align="center" valign="top">Daniel Seghers<br><a href="https://www.sammlung.pinakothek.de/en/artwork/y7GE6904PV"><em>Holy Family with Floral Wreath</em></a></td>
  </tr>
</table>

<td>
  <a href="ССЫЛКА_НА_ВИДЕО">
    <img src="screenshots_&amp;_videos/BeFit-Weight-Garden.png"
         width="220"
         alt="Be Fit — Watch demo">
  </a>
</td>

### Artwork credits

Digital reproductions © [Bayerische Staatsgemäldesammlungen](https://www.sammlung.pinakothek.de/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Backgrounds are scaled for display. Credits for all paintings used in the app are available in settings.

<!-- Add the uploaded demo video's link here on its own line. -->

## Data and AI Connection

Your diary is stored on your phone. Meal descriptions and attached photos are sent to the connected service when you press Send.

## About the Project

Be Fit is an independent project for Android 8.0 and later, currently under development.

This repository is a public showcase for the app, with its description, screenshots, and demo video. The source code remains private. 

The last version of the app is available in Releases. Download, pass Google protect check and install on your phone. Install over the previous version when updating.
