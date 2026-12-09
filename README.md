# Ex no.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.
## Name: Sowmiya R
## Reg No: 212225040420


# Aim: 
To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# AI Tools Required: 
- ChatGPT 
- Google Gemini
  
# Objective

- To develop a personal productivity assistant using prompt engineering.
- To understand how Large Language Models respond to different prompts.
- To organise daily activities using natural language instructions.
- To generate personalised suggestions based on user preferences.
- To understand the importance of simple and advanced prompt designs.

# Explanation

A prompt-based application is an application that uses instructions or questions (prompts) to interact with an Artificial Intelligence model and generate suitable responses.
In this experiment, a Personal Productivity Assistant is designed using ChatGPT. It helps users manage their daily activities through natural language instructions.
The assistant can:
- Organise daily tasks based on priority and deadlines.
- Create schedules according to available time.
- Suggest wellness tips for a healthy routine.
- Answer general questions.
- Adapt its responses based on user preferences and feedback.

## Main Prompt

"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user's changing preferences over time."

# Prompt Development Stages

### Stage 1 - Basic Prompt
```
Act as a personal assistant. Help me organise my daily tasks.
```

### Stage 2 – Role-Based Prompt

```
Act as a personal productivity assistant. Help me organise my daily tasks based on their importance and deadlines.
```

### Stage 3 – Detailed Prompt

```
Act as a personal productivity assistant. Accept my daily tasks, classify them as High, Medium, or Low priority, identify deadlines, and display completed and pending tasks in a table. Suggest which task I should complete first.
```

### Stage 4 – Advanced Personalised Prompt

```
Act as an adaptive personal productivity assistant. Manage my daily tasks, organise my schedule, suggest wellness tips, and answer general questions. Consider my available time, deadlines, and explicitly shared preferences. Adapt your suggestions based on my feedback and present the results in a clear format.
```

##  Problem Statement

Managing daily activities such as assignments, studying, meetings, and personal tasks can be difficult without proper planning. Users may forget deadlines, waste time, or fail to maintain a healthy routine.
To overcome these problems, a prompt-based Personal Productivity Assistant is designed using ChatGPT. It accepts natural language instructions and generates organised responses to help users manage their daily activities efficiently.

## Application Features

### 1. Daily Task Manager

- Accepts daily tasks through natural language.
- Classifies tasks based on priority.
- Identifies deadlines.
- Displays completed and pending tasks.
- Suggests which task should be completed first.

### 2. Smart Scheduler

- Creates schedules based on available time.
- Arranges activities in chronological order.
- Identifies overlapping tasks.
- Suggests suitable free time slots.
- Helps users manage their time effectively.

### 3. Wellness Tips Generator

- Provides hydration reminders.
- Suggests simple exercises and stretching activities.
- Recommends screen-time breaks.
- Encourages healthy daily habits.
- Provides suggestions based on user requirements.

### 4. General Query Assistant

- Answers general questions.
- Explains technical and non-technical concepts.
- Provides simple explanations with examples.
- Understands natural language questions.
- Asks for clarification when necessary.

##  Prompt Design

### Prompt 1 – Daily Task Manager

```
Act as a personal task management assistant.

Accept my daily tasks in natural language.
Classify each task as High, Medium, or Low priority.
Identify deadlines and display completed and pending tasks.
Present the tasks in a table.
Suggest which task I should complete first.
```

### Prompt 2 – Smart Scheduler

```
Act as a smart scheduling assistant.

Consider my available time and list of activities.
Arrange the activities into suitable time slots.
Identify overlapping schedules and suggest free time.
Display the final schedule in chronological order using a table.
```

### Prompt 3 – Wellness Tips Generator

```
Act as a personal wellness assistant.

Suggest simple wellness tips for a student who spends
long hours studying using a laptop.

Include hydration, exercise, screen-time breaks,
stretching, and healthy habits.
Present the suggestions as a checklist.
```

### Prompt 4 – General Query Assistant

```
Act as a general-purpose AI assistant.

Understand the user's question and provide accurate,
relevant, and easy-to-understand answers.

Use simple language and provide examples wherever necessary.
If the question is unclear, ask for clarification.
```

### Prompt 5 – Personalisation and Memory

```
Act as an adaptive personal productivity assistant.

Use the preferences explicitly shared by the user during
the conversation to personalise your responses.

Consider the user's preferred study time, break duration,
and task priorities when creating schedules.

Adapt your suggestions based on user feedback.
Do not assume personal preferences without asking.
Allow the user to update their preferences whenever needed.
```


## Implementation and Sample Interactions

### 1. Daily Task Manager

**Input Prompt:**

```
I have three tasks today:
1. Practise Java for one hour.
2. Complete my DBMS assignment.
3. Revise database concepts.

Organise these tasks based on priority and suggest
which task I should complete first.
```

**Expected Output:**

| Task                     | Priority | Status  |
| ------------------------ | -------- | ------- |
| Practise Java            | High     | Pending |
| Complete DBMS assignment | High     | Pending |
| Revise database concepts | Medium   | Pending |

**Suggestion:** Complete the DBMS assignment first if it has an earlier deadline. Then practise Java and revise database concepts.

**Observation:** The assistant organises tasks according to their importance and helps the user decide what to do first.

### 2. Smart Scheduler

**Input Prompt:**

```
I am free from 5 PM to 9 PM.
I need to practise Java, study DBMS, complete an assignment,
and revise today's topics.

Create a suitable schedule with short breaks.
```

**Expected Output:**

| Time              | Activity      |
| ----------------- | ------------- |
| 5:00 PM – 6:00 PM | Java Practice |
| 6:00 PM – 6:15 PM | Short Break   |
| 6:15 PM – 7:15 PM | DBMS Study    |
| 7:15 PM – 8:15 PM | Assignment    |
| 8:15 PM – 9:00 PM | Revision      |

**Observation:** The assistant creates a time-based schedule and includes breaks to improve productivity.

### 3. Wellness Tips Generator
**Input Prompt:**

```
I spend many hours studying using my laptop.
Suggest some simple wellness tips to maintain a healthy routine.
```

**Expected Output:**
1. Drink water regularly throughout the day.
2. Take short breaks during long study sessions.
3. Stretch your neck, shoulders, and back.
4. Follow a comfortable sitting posture.
5. Take a short walk whenever possible.
6. Maintain a regular sleep schedule.

**Observation:** The assistant provides simple wellness suggestions to support a healthy study routine.

### 4. General Query Assistant

**Input Prompt:**

```
Explain the difference between Java and Python
in simple language with examples.
```

**Expected Output:**

| Java                                                              | Python                                                |
| ----------------------------------------------------------------- | ----------------------------------------------------- |
| Java is a programming language with static typing.                | Python is a programming language with dynamic typing. |
| Requires compilation before execution.                            | Commonly executed through an interpreter.             |
| Uses more structured syntax.                                      | Uses simpler and shorter syntax.                      |
| Commonly used in enterprise applications and Android development. | Commonly used in AI, data science, and automation.    |

**Example:**

Java:

```
int a = 10;
System.out.println(a);
```

Python:

```
a = 10print(a)
```

**Observation:** The assistant explains technical concepts in simple language and provides examples to improve understanding.

### 5. Personalisation and Memory

**Input Prompt:**

```
My preferred study time is evening.
I prefer short breaks and want to spend more time
practising coding.

Use these preferences to create a study schedule.
```

**Expected Output:**

| Time              | Activity          |
| ----------------- | ----------------- |
| 5:00 PM – 6:30 PM | Coding Practice   |
| 6:30 PM – 6:40 PM | Short Break       |
| 6:40 PM – 7:40 PM | Technical Subject |
| 7:40 PM – 7:50 PM | Short Break       |
| 7:50 PM – 9:00 PM | Coding Revision   |

**Observation:** The assistant uses the preferences shared in the conversation to generate a personalised schedule. This demonstrates preference adaptation within the interaction; it does not necessarily mean permanent memory is enabled.


## Advantages

1. Saves time by organising daily activities.
2. Improves time management and productivity.
3. Provides personalised suggestions.
4. Reduces the effort required for manual planning.
5. Supports natural language interaction.
6. Helps users maintain a balanced daily routine.

## Limitations

1. AI-generated responses may sometimes be inaccurate.
2. The assistant may misunderstand unclear instructions.
3. Automatic notifications require additional application integration.
4. Personalisation depends on the available conversation context or configured memory.
5. Internet access may be required to use cloud-based AI services.

# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
