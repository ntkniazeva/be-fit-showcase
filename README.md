# Be Fit

[**Download APK · Android 8.0+**](https://github.com/ntkniazeva/be-fit-showcase/releases/download/v0.2.30/BeFit-0.2.30.apk)

An Android diary for tracking weight, steps, and calorie intake, with an interface inspired by the Flemish art collection of the Alte Pinakothek in Munich.

Be Fit helps you track weight changes, log meals, and keep a record of your daily walking. Flemish paintings from the Bayerische Staatsgemäldesammlungen collection form the backgrounds, while translucent panels keep the artwork visible. Each theme can be adjusted to suit your preferences.

## Features

- **Weight.** Log measurements, view your history, and follow a line toward your goal weight.
- **Food.** Keep a meal diary and track calories consumed and your remaining daily allowance.
- **AI input.** Describe a meal using voice input in your keyboard, type it, or attach a photo to estimate calories and ingredients through a connected ChatGPT account. Review and edit the result before saving.
- **Steps.** Count steps using your phone’s sensor, pause and resume tracking, enter steps manually, calculate calories burned by walking, and view your daily history.
- **Goal.** Set a target weight and date, calculate calorie allowance per day, plan weight change per week, and see your actual average weekly change.
- **Backup.** Export your diary to a file and restore it later.

## How It Works

1. **Set your goal.** In **Goal**, enter your weight, height, age, sex, and activity level, then choose your target weight and date. Tap **Calculate** and **Save** to set your daily calorie target and planned weekly weight change.

2. **Enable automatic steps.** In **Steps**, tap **Sensor** and allow access to **Physical activity** when prompted. The app then counts steps automatically using your phone's step sensor. You can also grant access through **Android Settings → Apps → Be Fit → Permissions → Physical activity → Allow**. Menu names may vary by phone; this permission is required on Android 10 and later. Step counts can also be entered manually.

3. **See how walking affects your food budget.** Be Fit estimates calories burned by walking from your step count, weight, and height. These calories increase your daily allowance in **Food**, while logged meals reduce the calories remaining:

   **Remaining calories = daily calorie target + estimated walking calories − calories eaten.**

4. **Compare your progress with your plan.** Log measurements in **Weight**. A separate goal line shows the planned path to your target weight and date, so you can compare your measurements with it. In **Goal**, tap the arrow beside the planned weekly change to see **Actual change**: your average weekly weight change since the first measurement, once enough history is available.

## Four Art Themes

| Theme | Character | Artists |
| --- | --- | --- |
| Baroque | Deep, warm colours and expressive figures | Peter Paul Rubens, Jan Wildens |
| Floral Atlas | Flowers, still lifes, and soft natural colours | Jacob Melchior van Herck, Franz de Hamilton, Frans Snyders, Daniel Seghers |
| Northern Light | A light palette with blue and sandy tones | Pieter Bruegel the Elder, Jan Brueghel the Elder, Paul de Vos |
| Flemish Everyday Life | Everyday scenes with a warm, intimate atmosphere | Adriaen Brouwer, Frans Snyders, David Teniers the Younger |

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
    <td><img src="screenshots/weight.jpg" width="220" alt="Be Fit — Weight"></td>
    <td><img src="screenshots/food.jpg" width="220" alt="Be Fit — Food"></td>
    <td><img src="screenshots/steps.jpg" width="220" alt="Be Fit — Steps"></td>
    <td><img src="screenshots/goal.jpg" width="220" alt="Be Fit — Goal"></td>
  </tr>
  <tr>
    <td align="center" valign="top">Jacob Melchior van Herck<br><a href="https://www.sammlung.pinakothek.de/en/artwork/2mxqBy7L8b"><em>Flowers in a Vase with Handles</em></a></td>
    <td align="center" valign="top">Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/0vxon1v42V"><em>Two Satyrs</em></a></td>
    <td align="center" valign="top">Peter Paul Rubens<br><a href="https://www.sammlung.pinakothek.de/en/artwork/ma4dqj6xrO"><em>St Christopher</em></a></td>
    <td align="center" valign="top">Daniel Seghers<br><a href="https://www.sammlung.pinakothek.de/en/artwork/y7GE6904PV"><em>Holy Family with Floral Wreath</em></a></td>
  </tr>
</table>

### Artwork credits

Digital reproductions © [Bayerische Staatsgemäldesammlungen](https://www.sammlung.pinakothek.de/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Backgrounds are cropped and scaled for display, with interface elements overlaid. Credits for all paintings used in the app are available in its artwork and licences section.

<!-- Add the uploaded demo video's link here on its own line. -->

## Data and AI Connection

Your diary is stored on your phone. Logging weight, meals, and steps does not require an AI connection; the core diary works offline.

AI input is optional, connects through your own ChatGPT account, requires an internet connection, and spends your Work/Codex limits. Meal descriptions and attached photos are sent to the connected service when you press Send. A meal is added to your diary only when you save it.

## About the Project

Be Fit is an independent project for Android 8.0 and later, currently under active development.

This repository is a public showcase for the app, with its description, screenshots, and demo video. The source code remains private.
