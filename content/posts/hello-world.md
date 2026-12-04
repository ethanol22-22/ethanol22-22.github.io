---
title: "Week of 11/30 - 12/4"
date: 2026-12-03
draft: false
---

## Learning how to make a website.
MVTHS Engineering and Robotics students are required to make a website in order to write blog posts about their projects and have a resume to show. We were given the options to use a website builder such as Wix or to make your own. So I chose to build my own using HTML coding from scratch; after a long time it was very tedious to write so much code and develop a site. So after asking around, Hugo was talked about a lot, so I decided to research and learn about this static site generator.

<img src="/images/week-11-30-12-4/Hugo.jpg" alt="Hugo logo" style="display: block; margin: 1.5rem auto; width: 65%; max-width: 480px; height: auto;" />

## Building my website.
I’ve decided to use Hugo, which is a free, open source static site generator written in the Go programming language. I used multiple things: PowerShell scripts, Visual Studio Code, GitHub, and Vercel to create the site. Hugo allowed me to pick a theme, so I picked the theme PaperMod, which is a nice, minimalistic theme and easy to get around. Though during my first attempt to upload the website to Vercel through a GitHub repository, the theme fully broke and just didn’t work. After many attempts of trying to fix it, googling solutions, and asking upperclassmen, it still didn’t work, so I decided to delete the website and start over.

<img src="/images/week-11-30-12-4/BrokenWebsite.png" alt="Broken website screenshot" style="display: block; margin: 1.5rem auto; width: 80%; max-width: 650px; height: auto;" />

## Trying to build the website again.
The next day, I decided to attempt to fix the issue again by watching a couple of videos and rereading every step. Using GitHub and PowerShell scripts, I was able to redownload everything into Visual Studio Code. However, an issue arose again where PaperMod kept giving errors. So I tried changing the theme to Hello-Friend-NG, but it still gave errors. Reading the GitHub documentation, it required me to download Go and Chocolatey. However, the file couldn’t find these and still gave errors. So I deleted the whole folder and file to start over.

## Thinking about the lightbox project.
Taking a break from building the website to work on the lightbox project. Going back to the guides, I made a breadboard Arduino, which is simply a cheaper Arduino, though I haven’t started programming or testing if the board works. So I went to the brainstorming part of the project where I would make an air quality sensor to change the color of the tree leaves ranging from green, yellow, orange, red, purple, to maroon using the AQI table values, with green meaning good air quality while maroon means bad air quality. I went part searching for the air quality sensor and settled on the Adafruit SGP30 Air Quality Sensor Breakout, which can sense the air quality.

<img src="/images/week-11-30-12-4/Component.jpg" alt="Adafruit SGP30 Air Quality Sensor Breakout" style="display: block; margin: 1.5rem auto; width: 70%; max-width: 550px; height: auto;" />

<img src="/images/week-11-30-12-4/GuideForBreadboard.webp" alt="Breadboard schematic guide" style="display: block; margin: 1.5rem auto; width: 75%; max-width: 600px; height: auto;" />

## Fully completed website.
I decided to create my website at home after running out of time in class to finish it. Getting onto my computer at home, I once again used Hugo and attempted the PaperMod theme again. After some more reading on the GitHub repository for the PaperMod theme, I realized that the issue was that in version 1 of my website I named the wrong file for the workflow, which after fixing that mistake everything was able to be pushed into my GitHub repository. Instead of using Vercel, I used GitHub Pages, which made the process of making the website public much easier. So after all this time, you are all now looking at the completed and finished product of my website.

<img src="/images/week-11-30-12-4/TheFix.png" alt="VS Code workflow file fix" style="display: block; margin: 1.5rem auto; width: 70%; max-width: 550px; height: auto;" />
