Welcome to the demo-auto-test-android wiki!

This project was created in order to demonstrate a working example of automated functional test cases for [SeriesGuide](https://github.com/UweTrottmann/SeriesGuide). SeriesGuide is a public licensed Android app created by Uwe Trottman that allows Android users to track tv shows and episodes. 

## Test project
This test project aims to demonstrate how Appium, Cucumber and Ruby can be used in order to create automated test cases for an Android app. 

This project has been created and tested on Mac OSX El Capitan with Appium v. 1.5.3, Genymotion Custom Phone - 6.0.0 - API 23 - 768x1280, ruby v. 2.0.0p648, 

### Pre-requisites
In order to run the test project, you will require the following installations: 

* Github [demo-auto-test-android](https://github.com/holler4amarshall/demo-auto-test-android) project downloaded on your computer

1. Create a folder on your computer for 'android-automation'
2. Download this repository to folder from step #1 as per standard Git procedure
Note that the test project already includes Uwe Trottman's Series Guide inside /Features/Support

* [Appium](http://appium.io) installed on your computer & configured as follows: 

* [Genymotion](https://docs.genymotion.com/Content/01_Get_Started/Installation.htm) installed on your computer



### Execute tests
Following successful installation and configuration according to the pre-requisites, you can execute the tests using the following process: 

1. Play Genymotion emulator (Custom Phone - 6.0.0 - API23 - 768x1280)

2. Launch Appium (ensure it is listening to your emulator)

3. Run cucumber tests:

Via command line, access the root folder where you saved the test project (e.g., 'android-automation')

    >> cucumber -t @e2e_tests

(this will initiate the tests tagged as e2e that test features like adding a show, counting the show statistics, watching a show and re-counting the show statistics)


alternatively: 

    >> cucumber -t @component_tests
(this will initiate tests tagged as component tests)