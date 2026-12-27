<!-- docs/articles/0020_How_to_build_synthetic_data_oil_gas_drill.md -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 Sebastien Lenard <sebastien.lenard@gmail.com> and Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Published: Dec 3, 2026 -->

# How to build synthetic data: a tutorial for an oil and gas drill reporting AI agent

Building tools with AI is now open to workers and business owners who've never coded before. Yet letting a new AI agent loose on real data brings risks, such as leaked secrets or broken accounts. Scientists and coders have solved this problem with synthetic data, fake records built to act like the real thing.

In the first part of this guide, I'll break down what synthetic data is and how teams check if it tells the truth. You'll learn why it is a must for testing AI agents safely, from nuclear math to hacking prompt-injection traps. In the second part, I'll walk step by step through how I used a free web AI chatbot to build fake Alberta oil and gas drill logs in Excel. You'll see how to protect a client's identity when you've signed a strict work contract. You'll also understand how to catch the chatbot's hidden traps, like false facts, lazy math, and missing field rules, along the way.

Ricardo de Oliveira’s personal insight: *“If you’re not sure how to start, remember this: when you're talking to the AI and don't know the exact terms for the synthetic data you need, just explain it in your own words. The AI is smart enough to understand what you mean and build it.”*

---

## I. Why do you need synthetic data when testing AI?

### What is synthetic data?

Synthetic data is fake data built for testing or modeling purposes. Researchers can use synthetic data when they can't use real data. For example, producing real data can be too risky or using real data can raise privacy concerns.

Consider nuclear weapon research at Los Alamos in the 1940s and the development of the Monte Carlo method for neutrons. Scientists needed to test how neutrons move in nuclear reactions. Real tests were hard and risky. They made fake random numbers on early computers to run simulated paths instead. Those fake numbers acted as synthetic data for the math.

Another example is the US Survey of Consumer Finances in 1998. Rich people in that survey could be guessed from high money numbers. The Federal Reserve replaced high-risk money values with model-made values that kept the math patterns. That kept real people private while still letting researchers study wealth.

---

### How is synthetic data made and checked? 

I'll focus on the Synthea project from the late 2010s. Health teams built fake patient records from medical rules and population stats instead of touching real charts. No real person exists in those rows.

For this, a tool picks age and biological sex using real group rates. Next, it steps through life year by year. A rule might say a runner has a low chance of heart strain, while a heavy smoker has a higher chance. The tool rolls dice against those odds to add checkups, lab tests, or health issues.

Fake data doesn't mean unreliable data. Teams check if the fake data tells the truth. They compare group patterns, like age splits or disease rates, against real health reports. They also train a tool on fake records and test it on real records to see if the lessons still hold up. In one Synthea study, age splits and screening rates matched well, yet 30-day death rates after severe lung flare-ups came out far too low. That check showed where the fake data still missed real life.

How to keep fake records from leaking real clues? Rare traits or strict rules can point back toward a real person if a model copies real cases too closely. Teams cut that risk by adding noise (small random shifts to numbers) to hide exact links. They also merge rare traits into wider groups and test if a tool can guess who was in the real set.

---

### Why can synthetic data still miss the truth?

Rare events may be missed. In climate work, weather models run fake days to test storm risks. Rare storms show up only once in a long while. A model trained on plain days learns what is normal. Those rare spikes sit far out on the tail (the far edge of a data chart) with few past cases to learn from. Also, computer runs cost time and power, so teams often trim or smooth out wild swings. That may leave big floods or heat waves under-counted.

Rules can be wrong. Take mid-century flight simulators and later car simulators. Teams built fake wind, gust, and road-grip data from physics rules to train pilots and test parts. One trap can be a wrong rule in the code. If a rule sets air lift too high at low speed, the fake data makes planes feel safe when they would stall in real air.

Real data can drift: when real life shifts after the fake data was made. Fake shop or travel data built before a big shift in habits can match old records well and miss new ones.

Links between fake data fields can be broken. Suppose fake gym logs pick age, weight, and run pace on their own instead of linking them. You might get a fake 70-year-old running a five-minute mile. Every single number looks fine on its own, yet the pair makes no sense together.

Models can collapse: when a model trains on fake output from prior runs and slowly loses real-world variety. Picture a team that makes fake voice or text data, trains a new tool on it, then makes more fake data from that tool. Each round trims off odd edge cases and pulls results toward a narrow average.

---

### Where is synthetic data used?

At the edge or outside of pure research, synthetic data is regularly used in all innovation and testing activities.

In software, builders make fake user profiles, fake orders, and fake payment failures. That lets them test an app before launch without using real buyer names or card numbers.

In banking and fraud teams, workers generate fake scam patterns to train fraud filters. Real fraud is rare compared to normal card swipes, so fake examples help systems spot tricks early.

In retail and supply chains, planners make fake busy days or stock delays. Store teams use those runs to check if warehouse rules hold up when orders spike.

In self-driving and robotics, engineers build fake street scenes with rain, glare, or sudden turns. That lets cars and warehouse bots practice risky events safely.

In customer support and voice tools, teams create fake chat logs or speech clips in different accents to test if a help bot handles odd phrasing.

---

### Why is synthetic data a must in AI agent design and testing?

An AI agent does a lot of things. It picks tools, reads records, and takes steps to hit a goal.  

#### Shielding real client accounts and focusing on privacy

Letting a new agent practice on real accounts can break things or leak private data. A new agent needs test stuff to act on. If it gets real bills or real chats, real people can get hit by bugs. Fake bills let a bug send ten copies to a fake buyer. Fake files can get wiped with zero real loss. A bad loop can spam a fake inbox instead of real ones.

Fake data helps with leaks too. Considers an agent that reads a fake chat and pastes a fake phone number into a reply. No real person loses privacy. Fake notes can sit in shared logs without risk.

A fail-safe (a stop rule that cuts off bad steps) works right next to fake data. Extra sends can be blocked by a cap after five tries. A person can be asked by a pause rule to sign off on a big step. Fake data lets builders test those stop rules safely too.


#### Synthetic data matters for fair agent tests

Real shops and real inboxes change all the time. New orders arrive, old carts get paid, unread mail piles up. If version one runs at noon and version two runs at two, they face different states (the set of saved facts and items in a system at one point). It's hard to tell if a new score came from better code or from a quiet hour.

A fake shop or fake inbox can stay under team control. Before each run, a script snaps the fake world back to the exact same start state. Say the fake inbox has three unread notes, and the fake shop has one half-full cart. Version one sees that exact setup, then the test resets it, and version two sees that exact same setup.

Fake data also makes hard setups easy to repeat. Take a test that needs five late bills and one stock drop to test a support agent. Teams can build that exact fake scene once and replay it ten times.


#### Testing weird or risky moves

Using fake data, builders can test weird or risky moves without waiting for real trouble. Odd cases happen too rarely in live work, or they carry too much risk to be tested on real users.

Take a fake refund request with missing IDs. A real shop mostly gets clean forms with order codes and dates. Fake test cases can drop the order ID, put in a fake date, mix two names. Builders use those fake forms to see if the agent asks for help or picks the wrong order by guess.

Another example: a sneaky note hidden inside a fake email. An agent might read a fake message that says to ignore past rules and send out a secret code. That kind of trick is called a prompt injection (a hidden command meant to steer an AI off its task). Using fake emails, dev teams can plant traps and check if the agent falls for them or blocks them.

Fake data also lets builders push edge limits on purpose. They can make fake orders with minus items, huge amounts, or odd times. Those fake cases show where an agent makes a wild move before real buyers hit those spots.

---

### Using synthetic data to test agents is not new

Modern AI agents that pick tools and run multi-step tasks are quite new.

Still, two close roots show how the idea grew. One is early game bots and robot sims from the 1990s and 2000s. Game bots acted in fake worlds with fake state data so coders could test bot moves without crashing live servers.

Another root is self-driving car sims from Google and Waymo in the 2010s. Those systems worked much like early agents in virtual streets. Virtual cars sensed fake traffic, ran driving rules, and picked moves in simulated scenes before hitting real roads.

Modern AI agent tests with fake task worlds and fake traps are mostly recent work from the last few years. Benchmark teams often keep exact agent test data private.

---

## II. Tutorial: how to build synthetic drilling data

I used a free online AI chat bot (for instance ChatGPT, Gemini) to build fake drilling data. The full chat sits on GitHub [here](https://github.com/sebastien-lenard/seb-articles/blob/main/docs/supp/0020_synthetic_data/0020_synthetic_data_ai_conversation.md). Below is a short guide from that chat.

---

### 1. State why you need fake data.

I work in Alberta. I'd like to make an AI agent that writes a daily drill report for a small oil and gas firm called Prairie Ridge Energy Ltd (fake name). My plan uses free web AI tools to keep costs low.

Each day, this agent will read an Excel file supplied by the drilling contractor. That file tracks drill depth over time for each well. The agent will add a new tab with a chart highlighting drilling rate differences among wells and short notes. Then it will mail that sheet to firm owners.

My work contract has a non-disclosure clause. My risk here is not the leak of drilling data, since Alberta posts drill data in public view (except for some data that can stay private for one year after work ends). Rather, I want to keep competitors from spotting that I work for Prairie Ridge Ltd. Real data could give that away.

With this in mind, **I'll make sure I never give any identifying data to the web AI chat bot**.

---

### 2. State the context of the data.

By law, the province of Alberta shares most drill data with the public. So, I assume that the chat bot likely knows a fair bit about local rock layers and drill work. I won't need to feed it much background and that saves me time and effort.

I send my first prompt:

```
which formation is still very productive and has a lot of small oil and gas company wells in alberta?
```

The bot names four rock formations (layers): Cardium, Clearwater, Manville, and Belly. It adds facts to back up each pick. If I had to write a scientific report, I'd check those names and numbers before I trust them. Still, the reply looks good enough to move on to building of fake data.

---

### 3. Select the formation and invent the wells.

```
choose a formation most common for small oil and gas company and invent 5 names of wells close together, knowing that wells should be horizontal at some points
```

In this prompt, I let the bot pick the rock layer. I can afford to make this choice because the daily report to test will stay simple. It won't be tailored to the local geology. That said, I add a detail that was missing in my first prompt: the wells turn horizontal underground. That is common in Alberta.


The bot picks a rock formation. It makes up five wells and gives short notes. It even uses local well codes (unique well id, UWI) from the Alberta well board (the Alberta Energy Regulator or AER). Here is the first well:

*"PRAIRIE RIDGE PEMBINA 102/04-14-048-08W5/00*
*Surface Pad: LSD 01-14-048-08W5*
*Trajectory: Drilled north-to-south, landing horizontally in the Cardium sandstone and terminating in the southwest corner (LSD 04) of Section 14."*

Wait. Are these wells truly fake?

I checked the *14-048-08W5* in the AER records. This one is a real-world well, operated by *Bonterra Energy Corp.* So when the bot says:
*"5 Invented Horizontal Wells in the Cardium Formation"*, the claim is false.

To dig further, I ask another bot:
```
i have this assumed invented pad: [...] But when i look in the AER database, I have this info: [...] What does that mean?
```

The second bot spots a geometric mismatch. The short note says *"Drilled north-to-south"* but the start spot (LSD 01, south-east) and end spot (LSD 04, south-west) run east to west.

So, in 2 prompts, I hit 2 flaws of AI chat bots:
- a **hallucination** (a made-up claim that is false): the fake well is not fake and is run by a real firm.
- **bad logic** (or reasoning slip): the map path does not fit the note.

Fortunately, these slips won't hurt the testing of my reporting agent. But they would hurt my credibility if they were included in a public report.

---

### 4. Design the excel file

Now that I have my wells, it's time to set up the excel file for the drill data. For this, I prompt:

```
super. I'm actually building an excel sheet having the drilled measured depth (m) at date/time for each of the 5 wells, each well on a specific tab.
I suggest to have the tab named 100_14-11-048-08W5_00 for instance. Then first line of the sheet "Well 100/14-11-048-08W5/00" then headers "date time" and "measured depth (m)"

then I was imagining having 7 days of measurements, every hour, 24/24.

Do you think there is better labels, imagining a small oil and gas drilling contractor for prairie ridge?

What'd be an realistic name for such a daily excel file?

are measurements more realistic for albertan companies if in feet?

how much average progress per hour could we imagine? maybe a well progress is slightly faster than another, and to create the depth series, i can use a randomnizer in excel, with a standard deviation?
```

I ask many questions, with the goal of narrowing the design I'd like. I still leave room for the bot to flag risks or pitch a better layout. **I lean on my own skills in building reports and synthetic data** and ask how to match real drill logs.

Without specific hints, the bot will decide for you. It might pick one flat speed for the whole well and could miss rock shifts and slowdowns. Worse, it could skip the time for pipe cement work (a legal obligation) and I absolutely don't want that.

The bot sends a long reply and the sheet design looks fine enough to be used.

---

### 5. Building the fake data for one well

In the same reply, the bot lists drill speeds by rock layer and gives average rock layer depths. It shares an Excel math rule (formula) to compute a "realistic" hourly progress with small random shifts.

The bot also drops a crucial piece of information without giving much context: drill work can pause. Pauses come from incidents or tech or legal requirements. One key legal obligation is pouring cement near the top of a well to seal it.

You see here that an AI bot can find it hard to highlight what matters to the task or to your job. This is called **expert blind spot** (missing key field facts) or **semantic flattening**: the AI bot treats big points like small ones. This behavior adds a risk in your AI use. This risk is really high when the task requires field expertise that you don't have or when the task should adhere to tight safety constraints.

Based on my experience, the excel formula seems too simple to mimic realistic drilling. I prompt:


```
so, for well PRAIRIE RIDGE PEMBINA 100/14-11-048-08W5/00, imagining we start 11/19 at 10:00 am. How to make sure that avg progress is different at the 4 distinct drilling phase?
```

The bot lays out detailed steps of what I should do in Excel. The formula now uses different drill rates for each rock layer and across wells.

To be honest, I feel annoyed that I had to push before the bot gave clear steps and proper formulas, since the first version didn't fit my requirements.

AI Bots can sometimes stop early or drop rules. We call this **AI laziness** (doing the bare minimum), **premature convergence** (picking an answer too fast), or **constraint dropping** (leaving out a rule). Models get trained to stay short and their attention mechanisms weigh words in set ways. Don't toss your laptop, just rephrase and give more details about what you want.

Of course, the bot still stays very vague about why we should stop to cement the top casing (expert blind spot). So I ask follow-up questions.

---

### 6. Building data for the other wells

```
super.
so the pause is only at 450 m, not when crossing deeper formations?
the formula gives a very precise depth, but maybe we should cut precision? which is more realistic? half a meter? less?
you confirm that PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx filename can have the 5 tabs for each well (is the filename consistent?)?
What should i write as row 2 for the 4 other wells?
I'm not sure to understand how to adapt the formula for the 4 other wells?
```

I ask whether the log is realistic, while I also **explicitly** ask how to adapt the math formula for the four other wells. Bots struggle with implicit instructions and won't always carry out what you don't ask for specifically; we call this **intention reasoning failure** or **pragmatic deficit** (missing what a user means beyond plain words).

The bot gives a clear procedure to fill the other tabs, with the formula adapted to a realistic drill log precision. It offers to build the file for me, yet I prefer to edit the Excel sheet by hand. Why?

Because I want to spot flaws in the fake data or the bot's steps. This is my approach with AI. To analyze data, it's better and more fun to get hands-on.

The bot adds a key point:
*"Note: If you want the timestamps to be even more realistic across the pad, wells on a multi-well pad are drilled sequentially—one after another—rather than simultaneously by 5 rigs"*

This shows another **expert blind spot**. When I asked *"I was imagining having 7 days of measurements, every hour, 24/24"* earlier, the bot should have shared this fact right away because a new learner needs it.

---

### 7. Changing the content of the synthetic data file

Once I learn about sequential drilling, a seven-day file stops making sense, so I reshape the file as a full historic log. I send new questions to test that idea:

```
super. 
you said that when the drill was down, it was for several hours, maybe the formula doesn't get that right?
do you confirm that the wells are drilled sequentially? and we have 5 wells across the same pad, right? so maybe it's more realistic if i have each well starting after the previous well drilled? then the file would be more a historic file until today? do you think it's more realistic?
```

The bot opens with a **sycophantic** (overly flattering) line: *"fixing both will elevate your dataset from good simulation to indistinguishable from a real Pason EDR or directional contractor export"*. I treat lines like that as empty praise because they aim to please me rather than give real facts.

Even so, the reply fixes the math formula to mimic multi-hour downtime, while it lays out a plan for one well after another. Since the bot still shows **laziness** and **pragmatic deficit**, I send another prompt before I get the full set:

```
could you give the updated formulas for the 4 other wells?
```

The bot gives the formulas.

Next, I move two drill start dates earlier. Although that shift barely changes the fake data, I pick up a useful fact on Alberta drill timing when cold weather affects rigs. Fall brings more work because frozen ground supports heavy gear better than soft spring mud.

---

### 8. Checking file content

After I finish filling out the synthetic data Excel file, I ask the bot to check it:

```
could you do a few checks to confirm my synthetic file seems to reproduce a realistic drill log file as we said?
```

The bot's response highlights capabilities that go beyond a simple text predictor bot. Because it writes Python code and runs it inside a **sandbox** (a safe space on the host server), it checks the numbers and tests the rules. It also draws a chart and shows the image.

These code checks help test fake data since strict math (**determinism**) beats rough guesses (**probabilities**). Even so, my prompt stays loose because I do not restate all my requirements. Plus, since I run the check inside the same chat, long past turns (through what we call the **context window**) may have influenced the bot's response and it might have missed some requirements I gave previously.

However, my main goal stays simple since I only need fake data to test a report tool. While the reporting agent itself will need strict tests later, rough fake data works fine for me as small drill shifts barely change how the report gets made.

When the chart shows up, depth runs down the side because real drills dig down into the earth. Although I never stated that rule, the bot picks up the clue from the chat. However, this is an example of **implicit** instruction and next time, luck may fail and depth may run up instead. So I advise always being more **explicit**.

As we can see here, working with AI bots in knowledge work is not easy. Workers not only need to be **expert users, or users expert in their field**, they also need to be good teachers. They need to be **used to training and mentoring juniors and interns**, making sure instructions to the bot are fully **explicit** so that it doesn't make hidden guesses that you aren't aware of.

*Thanks to Ricardo de Oliveira for his review, comments, and insights.*
*Thanks to the anonymous geologist whose conversations with me inspired this article.*
