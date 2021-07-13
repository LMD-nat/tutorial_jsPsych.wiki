## Welcome to the **tutorial_jsPsych** wiki!

### Why are we using JavaScript?

That's a great question! So according to [Gustavo Juantorena](https://gjuantorena.medium.com/como-programar-f%C3%A1cilmente-experimentos-comportamentales-online-utilizando-jspysch-2a9d5c8c3b5), a PhD student in cognitive neuroscience from Argentina, coding psychology experiments in JavaScript with jsPsych and Cognition.run is useful for three main reasons: 

1. JavaScript is the language used by browsers, which makes it much easier to  make user interfaces in a web context.
2. The backend, that is, the communication with the server where experiments will be hosted is already done for you. 
3. jsPsych has a growing and proactive developer community, with lots of awesome features and a very responsive team.

You could also totally run these experiments in a lab locally on a machine. So you can cater to both online and in-person participants. 

### How do I get started?

The easiest way is to just jump right in and make a really simple experiment. 

Go to the [Cognition.run](https://www.cognition.run/register) page and sign up for an account. 

![The login page for cognition.run](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/login.png)

You'll reach a homepage where your tasks will be. You probably won't have any tasks yet, so go ahead and hit the **+ New task** button. 

![The homepage for cognition.run](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/tasks.png)

You'll need to give your task a name. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/config.png)

Click the Advanced configuration button and deselect the IP address box. This will protect the privacy of your participants. Also as a side-note, you should never ask your participants to provide personal information unless you are able to protect their info or anonymize their data. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/ip.png)

The system automatically makes a link for you to share with your participants. You'll see that no data has been collected because no one has done your experiment yet! 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/link.png)

Now you'll need to actually make the experiment, so click on **Configuration** and double-check that your task is named properly. Make sure to check the **Accepting participants** button. You can un-click this if ever your experiment has a bug and you don't want people to run if before you fix it. Click save, then click **Source code** on the next page. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/save.png)

You'll see three elements here on this page. They seem scary but I promise they aren't. On the left is the version of JsPsych, which you can change if you want to use an older version, but the system will select the newest version for you automatically. In the middle is the code editor. You only put JavaScript code in here, no need for HTML or CSS. On the far right is a preview of your task, which will refresh any time you add new code. It will also update any recorded data as you do the task, so you can make sure the right stuff is saving. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/editor.png)

If you're familiar with JavaScript code, you'll know that you usually need CSS and HTML (all the stuff in green and blue) to make it run. Not the case here. Normal code for this bonjour-hi task would look like this:

```js

<!DOCTYPE html>
<html>
    <head>
        <title>Bonjour-Hi</title>
<script src="jspsych/jspsych.js"></script>
<script src="jspsych/plugins/jspsych-html-keyboard-response.js"></script>
<link href="jspsych/css/jspsych.css" rel="stylesheet" type="text/css"></link>
    </head>
    <body></body>
    <script>
// Create an empty array that will contain our trials
    timeline = [];
// Next, create an object for that trial
    var trial_bjhi = {
        type: 'html-keyboard-response',
        stimulus: 'Bonjour Hi!'
    }

 // add the trial to timeline_array to tell the program to run this trial, and initiate
jsPsych.init({
    timeline: [trial_bjhi]
})
    </script>
</html>

```

This is basically the simplest possible experiment. It displays one thing and waits for the participant to respond.
if you paste this code into the code-editor window, it won't work, but if you use the code below, it will simply print **Bonjour-Hi!** in the task window, and thus in your browser! Cool, right?

Here's the code you'll need:

```js

// Create an empty array that will contain our trials
    timeline = [];
// Next, create an object for that trial
    var trial_bjhi = {
        type: 'html-keyboard-response',
        stimulus: 'Bonjour Hi!'
    }

 // add the trial to timeline_array to tell the program to run this trial, and initiate
jsPsych.init({
    timeline: [trial_bjhi]
})

```

And here's the output in the **Task Preview** window. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/bonjour.png)

Click on the **Task Preview**, and press any key to finish the trial. The system will log the stimulus, your reaction time and your response (the key you pressed) automatically. 

![](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/00_interest/tutorial/rt.png)

Try playing with this trial, see what you can do! Here is the [page](https://www.jspsych.org/plugins/jspsych-html-keyboard-response/) for ****html-keyboard-response****. See if you can figure out how to change how long **Bonjour-Hi!** stays on screen. *Hint*: the answer can be found in the last example of that jsPsych page. 


