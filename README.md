![App Brewery Banner](Documentation/AppBreweryBanner.png)

# Dicee

## Our Goal

The objective of this tutorial is to introduce you to the core programming concepts that will form the foundation of most of the apps you’ll build in the future. This app will teach you a lot of important programming knowledge, while building a neat dice app.

## What you will create

The app rolls two dice when the user taps the roll button. The checked-in controller does not implement shake-to-roll.


## What you will learn

* How to clone an existing Xcode project from GitHub.
* Create an app with behaviour and functionality.
* Create links between the Interface Builder files and code using IBActions and IBOutlets.
* Get familiar with the Xcode code editor.
* * Learn to use comments to annotate code.
* Understand and use Swift constants and variables.
* Understand and use collection types such as Swift arrays.
* Test and debug your app with the Xcode console.
* Learn about randomisation and how to generate random numbers in Swift.

## Project Overview

Dicee is a small iOS dice-rolling app and a companion project for The App Brewery's Complete App Development
Bootcamp.

## Features and Flow

The storyboard connects the roll button to `rollButtonPressed`. Each tap independently chooses an image from a
six-face dice image array and updates the two dice image views.

## Technology Stack

- Swift 5 and UIKit.
- Xcode project targeting iOS 13.0 or later.
- No external package dependencies or network services are configured.

## Repository Structure

- `Dicee-iOS13/`: Swift app delegate, scene delegate, view controller, storyboard, and assets.
- `Dicee-iOS13.xcodeproj/`: Xcode project and build settings.
- `Documentation/`: tutorial/readme images.

## Setup and Run

Open `Dicee-iOS13.xcodeproj` in Xcode, choose an iOS simulator or device, and run the `Dicee-iOS13` scheme.
No automated test target is included.

## Architecture and Integrations

`ViewController` owns the dice image array and updates the two `UIImageView` outlets in response to the
storyboard action. The app is self-contained and uses no permissions or external services.

## Roadmap and Known Limitations

- Rolling is button-driven; shake detection is not implemented in the source.
- No TODO/FIXME markers or tests were found.

## Verification Required

The Xcode project specifies iOS 13.0 and Swift 5.0; the current Xcode version needed to build it is not pinned.

>This is a companion project to The App Brewery's Complete App Development Bootcamp, check out the full course at [www.appbrewery.co](https://www.appbrewery.co/)

![End Banner](Documentation/readme-end-banner.png)

