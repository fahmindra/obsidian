---
index: 18
title: "How I Built an AI Personal Assistant in 10 Minutes (Tutorial)"
video_id: "UE-EqVYXpDk"
url: "https://www.youtube.com/watch?v=UE-EqVYXpDk"
channel: "Joshua Mayo"
duration_seconds: 1084
transcript_language: "en"
---

# How I Built an AI Personal Assistant in 10 Minutes (Tutorial)

Every morning, my OpenClaw agent goes
through all of my email inboxes, pulls
everything in, and sends me one simple
breakdown of what actually matters. It
highlights new brand deals, it flags
important or time-sensitive emails that
I need to respond to, and it filters out
all of the junk, and it even gives me a
quick summary so that I don't have to
dig through everything myself. And the
best part is I set this up once, and
it's been running in the background ever
since. But, getting to this point is
where most people get stuck. Because
when you first open OpenClaw, it feels
complicated. It feels very technical.
And if you set it up the wrong way, you
can even run into some serious issues
with security and access. So, in this
video, I'm going to walk you through the
entire setup from scratch in the
simplest way possible without all of the
fancy terms and jargon that you
typically get in these types of
tutorials. So that by the end, you'll
have your own agent running connected to
all of your apps and actually doing
useful work for you in the background
24/7. Now, if you've looked into
OpenClaw before, you've probably already
seen how people normally set this tool
up. It usually involves setting up their
own server like on your laptop or
something. This is exactly what I'm
using to run my OpenClaw agent. And the
reason I like Hostinger is because they
actually have a one-click OpenClaw
setup. And so, instead of having to do
everything manually yourself, you can
set it up in literally just minutes.
Now, I'm going to leave a special link
in the description of this video that
will give you a discount on your
OpenClaw VPS. So, definitely use that
link down below. But, once you click on
it, you'll land on this page right here.
From here, you're just going to click
get started, and it'll take you down to
the pricing options. So, you've got two
options. You've got the managed
OpenClaw, and then there's the OpenClaw
on VPS. Most of you watching are just
going to go with the managed OpenClaw
option. That's what I'm using for my
agent. And so, after you choose the
plan, it's going to bring you to this
page right here. Now, personally, I
would recommend going with at least the
12-month or the 24-month option here
because not only does it bring the cost
the monthly cost down quite a bit
compared to just paying month-to-month,
but it also works with the discount if
you use the link down below and if you
use coupon code Joshua Mayo. So, you're
getting the best deal overall with the
12-month plan. And so, for me
personally, I like to pay on a 12-month
basis to run my OpenClaw agent. Now,
this next part down here is important,
but I'm going to keep it really simple.
You're going to see an option here for
how you want to power your AI agent. And
you've basically got two options. The
first option is to connect your own API
keys, which if you uncheck this box
right here that says ready-to-use AI,
that basically means you'll need to
connect your own AI models using your
own API keys, which I definitely
wouldn't recommend for most people. The
second option is what they call
ready-to-use AI. And unless you already
know what you're doing with API keys, I
highly recommend going with just the
ready-to-use option. And you can do that
by making sure that this box is checked.
The advantage of this is that instead of
you having to go out and create accounts
and copy API keys and connect everything
manually, this basically handles all of
that for you in the background
automatically. And what it's doing is
giving your OpenClaw agent access to
multiple AI models right away without
any setup. So, you can still use things
like ChatGPT, Claude, and other models,
but you don't have to mess with any of
the technical stuff to get there. And it
works off of credits. So, you're
basically just preloading all of your
usage, and then as your agent runs, it
pulls from that balance. And for me
personally, this is what I use and would
recommend for most people. It's way more
simple, and it lets you focus on
actually using the agent instead of
setting up all of that technical stuff
at the beginning. There's also this
instant web search option, which I would
recommend you turning on by checking the
box. This just allows your agent to
actually browse the internet and pull in
real-time information without you having
to set anything up. So, just make sure
this box here is checked, and also make
sure to use coupon code Joshua Mayo
right here for an additional 10% off
your plan. After all of this, you'll go
ahead and create your Hostinger account,
and then you'll enter
details here. And again, just make sure
you've got coupon code Joshua Mayo
entered for the 10% discount. And once
that's done, you've made your purchase.
Now, it's going to take you to the setup
screen right here for your OpenClaw
server. This setup right here will take
about a minute, and so just wait for it
to finish. Once it's done, you'll see
this screen right here asking if you
want to connect your agent to Telegram
or WhatsApp. And you can see right here
that the Discord is coming soon. Now, I
would recommend that you connect your
agent to at least one of these messaging
apps because then you'll be able to
interact with your agent directly from
your phone. Otherwise, you'll have to
log in to this dashboard every single
time you want to interact with it. For
the sake of this video though, I'm just
going to go ahead and skip this step
because I'll show you how to connect one
of these apps later on in the video.
After that, it'll say you're all set,
and you're just going to click on this
button right here that says OpenClaw.
Then, it'll bring you right into your
OpenClaw dashboard. Once here, the first
thing you'll want to do is just type out
hello in this chat box down here. Just
literally type out hello and hit enter.
And what this is going to do is it's
going to initiate the identity setup.
Because right now, out of the box,
OpenClaw has no idea who you are and how
you want to communicate with it. And so,
you have to tell it, right? And so, it's
going to ask you a couple of questions
like what should I call you, what do you
want to call me as in like you can give
your agent a specific name. And it'll
ask you also for your communication
style preference. So, I'll answer all of
these questions, and it's going to ask
what I would like to do next. Now, at
this point, your agent is technically
live. But right now, it's pretty much
useless because all it can do is chat
with you, right? It can't access your
emails, it can't check your calendar, it
can't actually do anything useful for
you yet, which kind of defeats the whole
purpose of the agent. So, naturally, the
next question becomes how do we actually
make this thing useful? Well, you first
have to understand how OpenClaw actually
works, okay? And there are basically
three core ideas that you have to
understand. Three things that every
agent you create needs to have in order
to be useful. The first one is the
model. The model is basically just the
brain of your agent. And so, think of
things like ChatGPT, Claude, and Gemini,
right? These are all examples of models.
And you can actually define which model
you want your agent to have. Different
models are better at different things.
Some are faster and cheaper, some are
slower but more accurate. So, for
example, if you're having your agent do
something simple like a simple task, you
probably don't need to be using the most
powerful model for that agent because
it'll cost you more money. But, if
you're building more complex
automations, then using a stronger model
will give you way better results, okay?
And this is something that most people
overlook when using OpenClaw. If
OpenClaw isn't working properly, it's
usually not the tool itself. It's more
than likely the model that you're using
for that particular agent. The second
core idea that you need to understand
are something called skills. Skills are
what actually give your agent abilities,
right? An easy way to think of them are
like apps for your AI agent. Skills are
what allow it to connect to your email
or your calendar or different platforms
and actually do things for you. Without
skills, your agent is basically just
another chatbot. But with skills, it
becomes useful. And then the third core
idea is something called cron jobs. A
cron job is simply a scheduled task.
It's basically you telling the agent to
run a specific task at a specific time
automatically. And so, instead of asking
it to check your email every single
morning, you can just set it once, and
it'll do it for you every single day
automatically. So, that's what a cron
job is. It's basically just an automated
scheduled task. And once you understand
those three core ideas, those three
things, everything else about this tool
starts to make a lot more sense. So, let
me go ahead and show you how all of this
actually works in a real example. What
we're going to do is set up a simple but
really powerful system using our agent.
We're going to create a morning brief.
And this is the exact system that I
showed you at the beginning of this
video where your agent scans your email
inboxes, finds anything important, and
sends you a clean summary every single
morning. And the way we're going to do
this is actually way simpler than you
probably think. But before we actually
build anything, there's one important
step that we need to do first, okay? And
you cannot skip this step. Right now,
your agent cannot access anything. It
can't see your emails, it can't check
your calendar, it can't pull data from
anywhere. So, if we tried to build our
morning brief right now, it wouldn't
work because OpenClaw doesn't just
automatically have access to your apps.
You have to connect them first. And the
easiest way to do this, in my opinion,
is by using something called Matin AI.
Now, the easiest way to think of Matin
is that it is a connector. It acts as a
bridge between OpenClaw and all of your
apps. And so, things like Gmail, Google
Calendar, Google Sheets, Telegram,
WhatsApp, all of that. So, instead of
trying to connect everything one by one
inside of Open Claw, which can get
really messy and things will inevitably
start breaking, you can just connect
everything inside Matton and then give
Open Claw access to that, right? It
makes everything way more reliable and
just overall more organized. So, here's
how to set this up. The first thing
you'll do is go to the Matton website,
which is just matton.ai.
Then, you'll create a free account and
once you're inside, you'll see a list of
different apps that you can connect.
From here, all you want to do is just
start connecting the apps that you
actually want your agent to use. And so,
for example, the first thing that I'm
going to connect is Gmail because we
want the agent to have access to our
email. So, for Gmail, I'll just click
right here on connect um and then here,
I'll just link my Gmail account. I'll
make sure to give it full access and
then click on continue. Now, you'll see
Gmail has been connected. But, you can
also connect things like Google
Calendars or Sheets or Telegram or
whatever you plan on using. You can see
here that there are a ton of apps that
you can connect. And all you're doing
here is just logging in and giving uh
Matton permission, right? And so, it's
super easy. Now, once all of your apps
are connected inside of Matton, we're
now going to link Matton to Open Claw.
So, first, we'll need to grab the API
keys from Matton, which you can find
right here. And so, we'll just copy
those keys and then go back into Open
Claw and tell it something like connect
Matton and use it for my integrations.
Here are um the API keys. And then, just
paste them in and then let the agent
configure it for you. Once that's done,
you can quickly confirm everything is
connected by asking it something like is
Matton connected and active. And once
that's confirmed, now your agent
actually has access to your app, which
means now we can finally build something
useful. And so, let's go ahead and
finally build that morning brief. Within
Open Claw, inside of the chat, start
with something like this. I want you to
create a daily morning email brief that
uses my Matton integrations to check my
Gmail for new brand deals, anything
time-sensitive, and junk mail. Send me a
clean summary every morning. And I like
to mention Matton specifically here just
so the agent knows to pull from the apps
that we already have connected. Now,
once you send that, it's going to ask
you a few follow-up questions like what
time do you want this to run? Uh what is
your time zone and where do you want the
summary sent to? In some situations, it
might even ask you how to define each
email. Like what exactly counts as a
brand deal email or as a time-sensitive
email? Are there specific keywords in
those emails that might make it qualify
as a brand deal email, right? So, just
answer the questions with as much detail
as possible. Like with any AI tool, the
more detailed you are, typically the
better the results. Now, one cool thing
about this is we can actually decide
where we want our agent to send the
morning brief. And so, we can have it
send it to us as an email, for example,
or in a messaging app like Telegram or
WhatsApp. Now, earlier in the video, you
had the opportunity to um connect either
Telegram or WhatsApp. If you didn't do
either at that time, that's fine. We can
quickly set it up now. Within the chat
box here, just tell the agent that you
want to set up either Telegram or
WhatsApp. For me, I prefer using
WhatsApp and so, I'll say, "Let's set up
WhatsApp." It'll then give you
instructions on exactly how to do it.
So, we would just follow these
instructions exactly as is to get it set
up. It's literally as simple as that.
Once it's connected though, all of your
future summaries and all of your
messages that you receive from the agent
should appear in the app of your choice.
Now, once you have something like the
morning brief set up, this is where
things start to get interesting because
at this point, you should have a solid
understanding of exactly how Open Claw
works. And so, now I want to take it a
step further, okay? Instead of having
our agent just organize information, I
want to start having it go out and find
new information for me. In other words,
I want it to research for me. So, let me
show you another example, another uh
real-life use case that I personally
find incredibly useful. We're going to
make what I call a niche research system
within Open Claw. And the idea here is
simple. Instead of you constantly
checking different websites, scrolling
through social media, trying to figure
out what's trending or what's changing
in your space, we can set up a system to
have your agent do that for you
automatically. So, for example, let's
say that you're in the YouTube space
like me, right? What we can do is tell
Open Claw to go out, search the
internet, search social media websites
like YouTube or Reddit or things like
that and find important updates or
trending topics that are relevant to my
niche and send us the things that
actually matter, okay? So, inside of the
chat, you can give it a prompt like
this. I want you to create a daily niche
research system that uses my Matton
integrations and web search to find the
most important updates and trending
topics in my niche on sites like YouTube
and Reddit. My YouTube niche is AI
tools, make money online, and personal
finance. Find three to five relevant
updates or trending video topics from
the past few days, summarize them in a
few sentences, and send them to me as a
daily summary. And send the summary to
WhatsApp. Now, once you send that, it's
going to go through the same exact
process. It'll ask you what time you
want it to run and it maybe a few other
questions and then it'll start building
the skill and scheduling it
automatically. And once it finishes,
you'll just want to check it really
quick and do a quick test. So, in the
chat box here, I'll say, "Run a test
now." And when you run this, once it's
done, what you'll notice is that it's
not just pulling random information. It
truly is giving you information that's
relevant to your niche. I mean, this is
the kind of information that you'd have
to spend hours digging for. Or in my
case, I actually pay someone um to
research topics like this every single
week. And it's pretty crazy to see that
we've gotten to a point where AI can do
this for me. And this is where it starts
to shift from just being like some
helpful tool to actually being valuable.
Because now, you're not just saving
time. Like in my situation, you're
potentially saving money. You're staying
ahead. You're able to spot trends way
faster and you're making better
decisions without having to constantly
be online. And in my opinion, this is
amazing. This is a game-changer. Now, at
this point, you should have a pretty
solid understanding of how Open Claw
works and how to actually use it in a
practical way. And the truth is,
everything that I just showed you in
this video is just scratching the
surface. Once you understand how to
connect your apps using a tool like
Matton, how to give it clear
instructions and let it run on a
schedule, you can pretty much, you know,
build anything that you want with this.
So, if you've been looking for a way to
actually use AI in your daily life or in
your business like in my case, this is
one of the most powerful tools that you
can start with. Hey, if you've enjoyed
this video, make sure to hit the like
button and subscribe to the channel if
you haven't already but you enjoy
content like this. Also, be sure to
leave a comment down below with any
questions that you have or leave a
comment telling other people what you
plan on building with Open Claw. Maybe
your idea can give other people ideas on
how they can use Open Claw in their life
or in their business. Hey, thanks so
much for watching and for being here. I
appreciate you so much and as always, I
will see you again in the next video.
Take care.