# About Cypress

Cypress is a frontend testing tool that allows us to fully test our website, e2e.
With Cypress, we can write tests, integrate it into our CI and record videos/images of our test runs.


# Installing Cypress 

In our project, Cypress is integrated into our CI : see [`.github/workflows/ci-pipeline.yml`](https://github.com/Mohamed-Redouane/SOEN390-Asymptotes/blob/main/.github/workflows/ci-pipeline.yml) 

To configure the cypress runner, go to the root directory of the project folder. 
After doing the usual npm installs; 

`npx install cypress` for a first time install, then 
`npx cypress open` for the interactive GUI. 
This will open cypress and prompt you for a selected browser after configuration is done on your end. 

![image](https://github.com/user-attachments/assets/c161c0f6-2845-41d1-8f4d-2c3ae4181df4)

Select E2E testing, and the browser of your choice. We use `Electron` for our CI. 

![image](https://github.com/user-attachments/assets/94131bd3-586b-42d9-9c8e-ebc7e42a0a51)
![image](https://github.com/user-attachments/assets/3367b86d-0565-4d12-970c-55019f7108b5)

# Cypress Testing 

As mentioned above, tests can be done in the interactive GUI, or from the command line. 
In the root directory, run `npx cypress run` for the full frontend E2E test suite: 
![image](https://github.com/user-attachments/assets/a61a63f4-4f44-42a8-98d2-c60247778d4d)

You can also specify a specific test file to run by doing for example
`npx cypress run --spec .\cypress\e2e\GoogleCalendarComponents.cy.js` , which will run cypress for that specific file. 

# How The Pipeline works
Whenever a pull-request is opened, one of the jobs blocking the merge is the Cypress test run. 
It first starts the cypress runner, then checks for test files. 
![image](https://github.com/user-attachments/assets/b50be431-6706-4165-830a-49b150c7baf6)

Once every test passes successfully, the merge is either approved or denied: 
![image](https://github.com/user-attachments/assets/5acaa450-7310-4223-ad87-35dbeebc7335)


-DV