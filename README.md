# Prework - *IOS 101 Page Color Switcher*

Submitted by: **Jason Chimdinma Jason**

Time spent: **1** hour spent in total

## Required Features

The following **required** functionality is completed:

- [X] Users are see a screen with three labels and a button
- [X] Tapping the button changes the screen color to a random color
 
## Video Walkthrough

Here is a reminder on how to embed Loom videos on GitHub. Feel free to remove this reminder once you upload your README. 

[Guide]](https://www.youtube.com/watch?v=GA92eKlYio4) .

## App Brainstorming (Step 4)
### Favorite Apps and Features
## 1. Spotify
- Personalized playlists based on listening history  
- Seamless device switching while playing music  

## 2. Notion
- Flexible page and database customization  
- Cross-device syncing with instant updates  

## 3. Google Photos
- Automatic backup of photos and videos  
- Smart search by people, places, or objects  

## 4. Instagram
- Engaging stories and reels format  
- Direct messaging with multimedia support  

---
# App Idea: FitSync

**FitSync** is a personal fitness tracking app designed to help users log meals, workouts, and track progress toward health goals.  
Key features would include:
- Easy meal logging through a nutrition database  
- Workout tracking with charts and progress insights  
- Goal-setting tools for fitness and nutrition  
- Optional integration with wearables for real-time activity data  
- AI-powered suggestions for improving nutrition and exercise routines  

The goal is to combine simplicity with actionable insights for sustainable fitness habits.

## Notes

### Broken IBAction Connections
After renaming an action method in the ViewController.swift file, the storyboard still pointed to the old method name (ToggleColorButton:), which caused an “unrecognized selector” runtime crash.
This required locating the outdated connection in the Connections Inspector, deleting it, and reconnecting the button to the correct @IBAction.

### Finding and Using Inspectors
Initially, locating specific panels like the Attribute Inspector and Connections Inspector in Xcode’s right-hand utilities panel was a challenge, making it harder to edit UI element properties or fix broken connections.

## License

    Copyright [yyyy] [name of copyright owner]

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
