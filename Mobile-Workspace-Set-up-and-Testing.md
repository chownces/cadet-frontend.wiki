# Mobile Workspace Set-up
### Libraries used
* react-responsive
* react-draggable
* styled-components
### Feature and render logic 
* Responsive on mobile 
* Draggable REPL

# Mobile Workspace Testing
## Testing options 
* Chrome/Firefox(etc.): developer mode -> toggle device/responsive
* Mobile devices(Android, IOS): 
    1. Make sure that both the computer and mobile device are connected to the same network
    2. `yarn run start` to start the server on localhost:8000 
    3. Find out the IP address of your network, more guide for [Windows](https://support.microsoft.com/en-us/windows/find-your-ip-address-f21a9bbc-c582-55cd-35e0-73431160a1b9) and [Macs](https://www.avg.com/en/signal/find-ip-address#:~:text=Open%20the%20Apple%20menu%20and,be%20displayed%20in%20the%20middle.)
    4. Open the browser on your mobile device and go to [IP}:8000
* Deploy to staging server or public version for usability test.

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