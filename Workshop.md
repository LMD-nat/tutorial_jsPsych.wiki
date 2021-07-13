### Welcome to the JsPsych and Cognition.run Tutorial page!

This workshop was held on July 9th, 2021 via Zoom in collaboration with CUPA and the LDM lab.

Here are the [slides](https://docs.google.com/presentation/d/1ZAh7hTLqUN_ZtBQx27fPhNOssGavjreQPBf8Bqd-lc4/edit?usp=sharing) from the presentation. [Email me](mailto:nathalie.germain@mail.concordia.ca) directly for a recording of the workshop. 

We built four very basic tasks written in JavaScript. Here is the code for each. You can simply copy and paste the code within the file into your code editor on Cognition.run and the task should run and save data. If you get stuck or need some help, please feel free to e-mail me. 

***

## Questionnaire

We built a very simple questionnaire that stores data in JSON format. Code for that [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/01_questionnaire/basic.js). 

We also looked at the Need For Cognition Questionnaire (Cacioppo, Petty, & Kao, 1984). We stored the labels on this likert scale into its own variable to save time and space, and we also used a parsing function, which converts the data from JSON into a CSV format. This makes our data easier to look at and work with later. Code for that [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/01_questionnaire/nfc.js). 

The latest version of JsPsych doesn't seem to like this function very much, so you'll have to change the library version in the top left corner from 6.3.1 to 6.1.0 for this to work.
***

## Language

Next we looked at plugins. Plugins define the kinds of trials or events that should occur during the experiment. There are tons of plugins to choose from, but if a plugin that suits our needs can't be found, we can edit an existing one or create our own. 

We edited a plugin called "moving-window", that defines a self-paced reading task. The original plugin is [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/02_language/original-moving-window.js), and the plugin we edited is [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/02_language/jspsych-moving-window.js).

You need to upload this plugin to Cognition.run before you run your experiment, so you'll need to click on the External JS/CSS tray and upload 
[this file](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/02_language/jspsych-moving-window.js) to Cognition. Make sure your file has the .js extension. 

Next you can paste in this [code](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/02_language/reading_task.js), which specifies the stimuli and trials we'd like to use for this self-paced reading task. Participants can read out loud to themselves, and should press the "l" key to move forward one word. You can enter any kind of string you'd like in the "words" parameter. 

This plugin will save the words you presented, and the reaction (or reading) time for each word. If this were a real world experiment, language researchers might be able to find differences in reading speed if the target word is code-switched (in a different language) or a cognate (a code-switched word that is very similar to its equivalent in the other language; i.e., banana and banane). 

***

## Flanker

We followed up our journey into plugins with a visit to the world of functions. Functions are useful for working with data that you don’t know in advance (ex. whether or not a participant will get 2/3 practice questions right), or with data given to you by the participant (ex. whether or not they consent to have their data used in an experiment). 

To get an idea for how functions work, we created a simple Flanker (Erisksen & Eriksen, 1974) task, which is designed to measure cognitive control and resolving conflict in judgements. Participants press the "z" key if the middle arrow points left, and "m" if the middle arrow points to the right. 

The code for the Flanker task with a fixation cross is available [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/03_flanker/flanker_script.js). The function within the flanker trials evaluates whether the participant pressed the correct key (true if yes, false if no), and saves that data to your data file as an item called **correct_response**, which is really helpful if you want to quickly evaluate how many questions the participant got right over the whole task. The participant **does not see whether or not they got the question right**. 

```js
  on_finish: function(data){
    if(jsPsych.pluginAPI.compareKeys(data.response, data.correct_response)){
      data.correct = true;
    } else {
      data.correct = false;
    }
```

Make sure that the trial object and function are enclosed together in curly brackets, like so:
 
```js
var one = {
  type: 'html-keyboard-response',
  stimulus: '<<<<<',
  choices: ['z','m'],
  data: {
    stimulus_type: 'congruent',
    target_direction: 'left',
    correct_response: 'z'
  },
  on_finish: function(data){
    if(jsPsych.pluginAPI.compareKeys(data.response, data.correct_response)){
      data.correct = true;
    } else {
      data.correct = false;
    }
  }
} 
```
 
Well, what if you want to give a participant feedback on how they're doing? In this case, you would use an additional function to present a stimulus to the participant, and not just save the data for yourself. This extra stimulus function looks like this:

```js
var feedback = {
  type: 'html-keyboard-response',
  stimulus: function(){
    var last_trial_correct = jsPsych.data.get().last(1).values()[0].correct;
    if(last_trial_correct){
      return "<p>Correct!</p>";
    } else {
      return "<p>Wrong.</p>";
    }
  }
}
```

This makes an additional trial: one flanker trial followed by a feedback, so you can save the two in an array and pass it on to the timeline.

You only need to define this feedback trial once, but you will need to put it into an array after each possible trial to make sure that the feedback comes up **after** the trial.

```js
on = {
  timeline: [one, feedback],
};
```
This Flanker task with feedback can be found [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/03_flanker/flanker-feedback.js). 

***

## Insides

For our last task, we played around with scripts, stimuli, and with accessibility. We made a theory-of-mind task that responds to clicks and touches on a mobile device to log participant responses. In this task, called the **Insides Task**, kids have to choose from two options what they think would go on the “inside” of the object. Some objects are animals, and some are machines.

Generally, kids with ASD are impaired in false-belief (a special kind of theory-of-mind), but not in this sort of task, which is all about naive biology (kids' first concepts and knowledge of biology).

This task has a few functions and moving parts that might be particularly useful to learn.

### Preload

The first is a **preload function**, which will force all your images to load before the task starts, so there are no delays in loading them onto the screen. 

```js
var preload = {
    type: 'preload',
    show_progress_bar: true,
    images: ['i1.png', 'i2.png', 'i3.png', 'i4.png', 'i5.png', 'i6.png', 'i7.png', 'i8.png', 'a1.png', 'a2.png', 'a3.png', 'a4.png', 'a5.png', 'a6.png', 'a7.png', 'a8.png']
};
```
Remember to push this preload trial **before** the task itself. 

```js
timeline.push(preload);
timeline.push(matrices); //from matrices.js, the actual task
```
### Counter

We can initialize a variable to count how many puzzles the participant got right, and show them their performance at the end of the task. We initialize a variable like this, starting at zero. 

```js
var totalScore = 0; //for logging the total number of correct responses
```
Then, for the trials within the task, we specify a function that adds +1 to this variable if the participant got the puzzle correct. There is also a bonus variable called totalSeen that adds +1 for each puzzle viewed by the participant.

```js
	on_finish:function(data){
		//score the response
		if(data.button_pressed == data.correct_ans){
			var gotitright = 1;
			totalScore += 1;
			console.log("correct");
		} else {
			var gotitright = 0;
			console.log("NOPE");
		}

		 jsPsych.data.addDataToLastTrial({
			  designation: "MATRIX-RESP",
			  correct: gotitright
            });

		totalSeen += 1;	//add to the total number of seen items
	}
};
```

Finally, at the end of the task, we can just display the final value of totalScore to our participants to tell them how they did!

```js
var goodbye = {
    type: "html-button-response",
    stimulus: function(){return "<p>This concludes the task.</p><p>Thank you for your participation!</p>" +
				  "<p><b>You got "+totalScore+" puzzles correct.</b>";},
    choices: ['Exit']
    };
```

### Timeout

Sometimes, we want to limit the amount of time participants can spend on a task, and we can do that with a timeout function. 

First we specify how long we thing the task should take in **minutes**. 

```js
var specDuration = 15; //number of MINUTES you want participants to be able to spend on the task. 
```

Then, we tell JsPsych to end this part of the timeline (the matrix response part) after a certain amount of time. If the participant takes too long to answer, this part of the timeline will end, and the participant will move on to feedback. We multiply our minutes variable, specDuration, by 60000 because JsPsych measures time in milliseconds.

```js
var matrix_proc = {
	timeline: [matrix_response],
	timeline_variables: matrixList,
	//function to terminate this timeline after a specific duration
	on_start: function(){
		setTimeout(function(){
		jsPsych.endCurrentTimeline();
		}, (specDuration*60000));
	}
};
```
Then we make sure that matrix_proc is added to the timeline for our matrices task. 

```js
var matrices = {
	timeline: [matrix_instructions, matrix_proc, matrix_goodbye]
}
```

The script for this task is available [here](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/04_insides/matrices.js). You'll have to upload it to the External JS/CSS tray on Cognition.run, along with this [matrix plugin](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/04_insides/jspsych-ravens-matrix.js). You also need to upload the stimuli (images), which are all in this [folder](https://github.com/LMD-nat/tutorial_jsPsych/tree/master/04_insides). You can paste this [code](https://github.com/LMD-nat/tutorial_jsPsych/blob/master/04_insides/timeline_script.js) into the code editor to run the task once the script, plugin, and stimuli are all in place, and the Insides Task should run! 


