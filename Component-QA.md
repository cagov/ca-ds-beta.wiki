Thank you for testing our design system components! We are at the very beginning of our formal roll out process so we appreciate your time, patience, and feedback on this initiative. 

This is not a test. There are no right/wrong answers. We want to understand all frustrations, likes, and dislikes of this experience. 

We are testing the system, not you. You can’t do anything wrong. As you review the system I’m going to ask you to, as much as possible, try to think out loud: to say what you’re looking at, what you’re trying to do, and what you’re thinking. This will be a big help to us.
 
We are not experts, and like to fail fast if we didn’t get it right. This gives us time to fix it. We value feedback on things that are not right or could be better if changed.

If you have any questions as we go along, just ask them. I may not be able to answer right away, since we’re interested in how people do when they don’t have someone sitting next to them to help. But if you still have any questions when we’re done I’ll try to answer them then.

The design system site: [designsystem.webstandards.ca.gov](https://designsystem.webstandards.ca.gov) contains information about using our components. 

Please give us some information about your current familiarity with the design system and any of the components.

## Assumptions about testers and available tool

- Familiarity with npm and Sass
- General local web development experience

- node/npm installed locally
- a command line tool

## Starting from scratch

- Open the command line

Use the commands below to:
	
- Create a new directory, enter the new directory, initialize a new npm project
- Install a component

```
mkdir ds-hello
cd ds-hello
npm init -y
npm i @cagov/ds-feedback
```

Code for sample HTML page below:

This includes a script tag to include a component's javascript without a build step:

```
<!DOCTYPE html>
<html>
<head>
  <title>Design system hello</title>
</head>
<body>
  <h1>Hi</h1>  

<script type="module" src="node_modules/@cagov/ds-feedback/dist/index.js"></script>
</body>
</html>
```

You'll need to grab the sample markup from your component's readme page: https://designsystem.webstandards.ca.gov/components/feedback/readme/

Back on the command line launch a local server with:

```
npx http-server
```

You should see a page with a working page feedback widget on it now


## Alternate test

All the information you need should be at  [designsystem.webstandards.ca.gov](https://designsystem.webstandards.ca.gov). Feel free to use any websites or development tools you would normally use to accomplish a task. 

1. Add the **Statewide header** to your webpage or site.

2. Add the **Link grid** component to your webpage or site.

    1. Change the links and text to the ones below or create your own.
        
        
        | Link | Text |
        | --- | --- |
        | /contact-us | Submit a comment |
        | https://www.ca.gov/ | Visit the California State Portal |
        | https://housing.ca.gov/ | Apply for rental assistance |

    2. Change the component’s link color to **#6A0DAD or** match your color scheme.

3. Add the **Page alert** component to your webpage or site.

    1. Modify the alert’s message to “Applications are still being accepted.” or create your own.