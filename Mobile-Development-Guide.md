## Setting up the Progressive Web App on your mobile device
For the optimal mobile experience, it is highly recommended to add Source Academy as a Progressive Web App (PWA) on your mobile device. This way, the browser interface will not hinder in-app navigation features.
#### Android Devices
1. Navigate to *https://sourceacademy.nus.edu.sg* on your mobile Chrome browser.
2. Click on the dropdown menu at the top right corner.
3. Select the "Add to Home screen" option and add the icon to your Home screen.

#### IOS Devices
1. Navigate to *https://sourceacademy.nus.edu.sg* on your mobile Safari browser.
2. Click on the share menu at the bottom browser navigation bar.
3. Select the "Add to Home Screen" option and add the icon to your Home screen.


## Pull Request Review Guide
With the introduction of the Mobile Workspace component, contributors and reviewers are required to perform the following ***manual browser resizing checks*** to ensure that the responsive features of the app are working as intended. This is an additional step on top of the current UI snapshot testing suite with Jest and Enzyme.

### Setting up a local live demo on your mobile device
1. Set up cadet-frontend on your computer (see the [README.md](https://github.com/source-academy/cadet-frontend) file)
2. `yarn run start` on your computer to start the server on localhost:8000
3. After successfully starting the server, you should see a line "On your network: http://*your_local_ip_address*:8000" in your terminal.
4. Ensure that your computer and mobile device are on the ***same*** network. Point your mobile browser at the above URL.
5. Follow steps 2 and 3 of the [PWA Setup Guide](https://github.com/chownces/cadet-frontend/wiki/Mobile-Development-Guide/_edit#setting-up-the-progressive-web-app-on-your-mobile-device) above

### Manual Browser Resizing Checks
Currently, there is a single breakpoint at 768px. Manual resizing checks should toggle between the desktop and mobile versions at this breakpoint.
#### App-wide features
1. Application Navbar:
    - Desktop Navbar collapses into a mobile hamburger menu and vice versa.

#### Playground features
1. 


## Mobile Developer Guide
## Mobile Workspace Set-up
### Libraries used
* react-responsive
* react-draggable
* styled-components
### Feature and render logic 
* Responsive on mobile 
* Draggable REPL


## Testing procedure
### Technical Testing
> Is it showing what we wanted/designed?
#### Navigation Bar
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
#### Editor
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
1  | Overflow| Add a single line long text | Able to drag left to right to view all content
2  | Overflow| Add multiple lines of text  | Side Progress bar shown, able to toggle 
#### Draggable REPL
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
#### Stepper
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
#### Draw Data Tool
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
#### Environment Visualizer
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------
#### Inspector
No.| Type| Procedure | Expected Behaviour
---|-----|-----------|--------------------


### Usability Testing 
> Do the users like the design?
Provide us feedback on Mobile Frontend!
1. Create Survey Form(Maybe provide a set of sample questions for future batches)
2. Collect user response
3. Analyze user response and Redesign(possibly making a mock)
4. Implement the finalized design.
5. Deploy and repeat. 