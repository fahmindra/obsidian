---
index: 8
title: "How to Build a Dropshipping Store With Claude AI - AutoDS"
video_id: "z55r6hmM3VY"
url: "https://www.youtube.com/watch?v=z55r6hmM3VY"
channel: "Joshua Mayo"
duration_seconds: 1173
transcript_language: "en"
---

# How to Build a Dropshipping Store With Claude AI - AutoDS

So, you can now use Claude to take a
Shopify store and turn it into a fully
custom high-converting drop shipping
store in one city. You just tell it what
you want and a few minutes later your
store looks exactly the way that you
described it. You don't need to hire a
developer, you don't need to buy a
premium theme, you don't even need to
know how to code. You just need the
right prompt. So, let me show you
exactly what I mean. This drop shipping
store that you see on the screen right
now is what I started with. And look,
it's fine, right? It looks like a lot of
the drop shipping stores that you've
seen out there. And this is the same
store after I ran it through Claude.
It's literally a night and day
difference. The second store has way
more detail, it feels way more custom,
and it's going to convert a lot better
than the first store. For the first time
ever, somebody with zero coding ability
can have complete control over how their
store looks and feel. And in this video,
I'm going to show you the entire
process. Getting a store live fast,
using Claude to make it look completely
custom, and then automating the
fulfillment side so orders take care of
themselves. Now, to make this as easy to
follow as possible for you, I've broken
down this whole entire thing into a few
steps. First, I'm going to get a store
live in minutes using this AI store
builder called Build Your Store. Second,
I'm going to show you how to set up
Claude. Third, I'll connect Claude
directly to Shopify.
Fourth, we'll use Claude to edit the
entire theme, not just tweak a few
sections here and there. Fifth, I'll
show you how to customize a product
page. And then after that, we'll make a
site-wide change to prove that Claude
isn't just limited to one page at a
time. It can make edits to the entire
website. The seventh step is I'll push
the entire store live. And then the
eighth step, I'm going to connect AutoDS
to the actual store so that it fulfills
its own orders automatically without me
having to touch a single thing. Okay?
Now, before we can actually edit
anything with Claude, we do need an
actual store to work with. Okay? So,
let's go ahead and get one live. So, I'm
going to head over to buildyourstore.ai.
This is a free tool that spins up a live
Shopify store for you. It picks the
theme and it loads that store with a set
of drop shipping products. And so,
you're not just starting from a blank
page. And I'll leave a link to this tool
down in the description so that you can
follow along with me. Another thing that
I like about this tool is that it's also
already plugged into a sourcing and
fulfillment system on the back end of
your store. And so, I'll come back and
talk about that later because it ends up
being the real difference between a
store that runs itself versus a store
that runs you. So, that link down below
in the description takes you to the
landing page and going to click right
here on build my free store and then
sign up with Google to skip the typing
and it'll walk you through a few quick
questions. So, just pick your niche or
you can click right here on I'm not sure
if you haven't decided yet and then just
pick a couple of banner images for your
home page. From there, it walks you into
creating your actual Shopify account.
With this, you get a 3-day free trial
and then it's only a dollar per month
for the first 3 months. And so, there's
basically no financial risk uh just to
test this out. For this, just pick the
basic plan that's more than enough to
start and you can skip adding your
business address for now. Once your
Shopify account exists, you'll link it
back to build your store and then
subscribe to grab the Shopify discount
and install the build your store app on
your store. Then, it'll ask you which
store you want, a free beginner store
with a starter theme and 10 preloaded
products or a paid more custom one
product setup. For this, we're just
going to go with the free option, partly
because it costs nothing, but honestly,
I also just kind of want to show you how
far Claude can take even the most basic
possible starting point. And here's the
part that actually matters, okay? So, to
get products loaded into your store at
all, you will have to register for
AutoDS right inside of this same flow.
But for this, you do get a 3-day free
trial to start, which is honestly plenty
of time to just kind of like test the
main features and decide if it's the
right fit before you actually pay
anything. So, go ahead and connect it to
your store that you just created, and
that's it. Fulfillment is now wired up
before we even touched the store's
design. Go ahead and click back over to
build your store, hit done, and pull up
your store. And there it is. A couple of
minutes and we've got this live store
here. We've got the homepage, product
pages, products already loaded into the
store. It's, you know, it's a solid
starting point, but it doesn't look like
the kind of custom store that we want,
right? It still looks exactly like a
dozen other drop shipping stores that
you've definitely seen before. And
that's exactly what we're going to fix
next, okay? So, that brings us to the
next step of this video. Let's go ahead
and get Claude set up. If you haven't
used Claude before, I want you to think
of it like kind of like just an AI
chatbot similar to ChatGPT, except it's
way more capable when it comes to
actually doing things for you, such as
editing real website code or connecting
into other tools and actually making
changes for you. Now, the feature that
we care about today is specifically
called Claude Code, okay? This is the
part that actually is going to go in and
edit your store for you. To use it, you
do you to have a paid plan with Claude.
Uh, the free version doesn't include
Claude code, and so go ahead and upgrade
if you haven't already. Next, we will
need a place for Claude code to actually
work. It can't just like work in the
cloud, okay? And so for that, we're
going to install something called Visual
Studio Code. It's completely free, and
it's what lets Claude connect directly
into our Shopify store, so that we can
edit the website just by chatting with
Claude. So, go ahead and download and
install that now, and I'll leave a link
to this uh, down below as well. And
then, we'll get Claude connected inside
of it. Once you've got Visual Studio
Code installed, it's going to look
something like this. Now, before Claude
can touch anything, we need to set up a
workspace. Basically, just give it a
folder to work out of, so that it can
connect to both our computer and our
store. To do this, click on file, new,
open folder, and create a folder for
this project. I'm just going to call
mine, uh, drop ship store editor.
Open it up, and this folder is going to
be the workspace that Claude uses to
edit our store. Next, click the
extensions icon on the left side, search
for Claude, and install the one
published by Anthropic. Once it's
installed, you'll see a Claude icon
appear in the top right, up here. Click
that, and it opens up a chat panel right
inside of your editor. It's the same
exact Claude that you would be talking
to normally. It's just that now, it's
sitting inside of the tool that can
actually, like, you know, uh, edit and
touch our files. And here's where it
gets really good, because we're going to
connect Claude directly to Shopify. It's
crazy that we can even do this. And
we're going to do this whole entire
thing just by talking to it. So, first,
I'm just going to ask Claude to install
the Shopify CLI. All that is is the
command line tool that lets it talk to
our store directly. It'll check what it
currently has installed and then walk
through the setup and ask uh to approve
a few steps along the way. Just go ahead
and walk through this and approve those
things as they come up. Once that's
done, tell Claude to connect to your
store and pull up a list of your themes.
It'll probably ask you to authenticate
and so go and grab your store's URL from
Shopify and paste it in when it asks for
it. And that should log you in. So now
head back to Claude and let it know that
you are authenticated, then have it pull
the theme list. You should see every
single theme that's currently installed
on your store, including the one that is
live. In our case, that's the theme that
the build your store uh {dot} AI just
generated for us. Now, before we touch
anything, do not edit your live theme
directly, okay? Because if something
breaks, it's going to break your actual
live store. So instead, just tell Claude
to duplicate the live theme first and
then have it work only on the copy from
here on out. And that copy is what we
are going to turn into something
completely custom. Now, if you pop over
to your Shopify admin and check your
themes, you should see that copy sitting
right there, brand new. And back in VS
Code, all of its files are now pulled
into our folder, ready to edit, okay? So
now we are officially all set up. So the
first thing I'm going to do is simply
tell Claude that I want to completely
rework this theme. I don't want this to
feel just like a generic Shopify theme
that has been slightly edited, right?
Like I want this to feel completely
custom and unique. And so I'll say uh
can you completely rework this theme to
be a premium Shopify drop shipping store
and then hit enter. It'll then ask me a
few questions just to make sure
understands what I'm looking for. So,
first it's asking what niche / product
category is this store selling? For
this, I'll choose general lifestyle
gadgets. Then it's asking what visual
style should the store have? Uh and then
finally, which conversion features do
you want built-in? And I'll just go
ahead and select all of these. And so,
after this, it'll go through and start
building the new store. Now, I'll be
100% honest with you here, okay? This
part can take a little bit longer, um
especially if you're having to make
multiple revisions. For example, the
first time I tried this off camera, the
store that Claude built for me was
basically just a modified version of the
basic theme with a couple of minor
adjustments. And that's not what we
want, right? Because we're looking for
basically a complete makeover. And so,
we have to be sure to explain that to
Claude. And then after a few sets of
revisions, I finally landed on this. The
new store that Claude built completely
from the original theme that we started
with. This store looks absolutely
phenomenal. Like it looks completely
custom. This does not look like a
generic Shopify theme, but it is. We're
still using the same exact like bones of
the original theme, but Claude was able
to restructure the code and add a bunch
of styling code to make it look way more
premium. Now, you may be thinking,
"Okay, that's great and all, Joshua, but
uh can Claude actually edit like
individual elements on the website?" So,
for example, let's just say that we
wanted to, I don't know, edit the
descriptions of all of the products just
to feel a bit more custom and not like
they were pulled out of a drop shipping
catalog. So, I'm going to head back into
Claude and type, "On this product page,
replace the plain description text with
a benefit-driven
layout. An icon next to each key
benefit, short and scannable, not
paragraph. And so, same as before, just
approve the changes as they come through
and give it a couple of minutes to work.
Once it's done, go ahead and refresh the
page,
and look at that. Instead of just a
boring wall of text, we've now got a
clean row of icons. Each icon is paired
with a short, punchy benefit, and this
just looks incredible. Okay, this is the
difference between a page that looks
like it was, you know, a pre-made
template, and one that actually holds
somebody's attention long enough to buy.
This looks like a custom theme, and
that's because it is a custom theme. And
again, everything it just built is fully
editable in the theme editor. The icons,
the text, the layout, all of it can be
edited. And so, for example, I want to
change the cart icon. Right now, it's
the default bag icon, and I want the
option to switch it to something else,
plus just kind of like polish it up a
little bit, okay? Maybe add like a small
animation when somebody adds something
to the cart, and just have a little bit
of control over the color of that little
notification number, okay? So, um I'm
going to head back into Cloud now, and
just type in change the shopping cart
icon site-wide.
Give me a few preset options to choose
from, a cart, a bag, a shopping cart,
and let me control the color of the cart
count notification. So, I'll type that,
then send it, and just give it a couple
of minutes, and once it's done, it'll
tell you exactly where to find the new
settings. So, let's go look. I'm going
to refresh the page here,
head into that section,
and there they are. We've got the bag,
the basket, and the shopping cart. And
so, I'm just going to switch to the
shopping cart, and down here, I can
change the cart count background color
and the number color, too. So, let's
make that green and black or, you know,
whatever color you want. And so, yeah, I
mean, that's super, super cool stuff.
And that's just one example of a
site-wide change, because now that
change is live everywhere that the cart
shows up on the website. And the best
part is that we never had to touch a
single line of code. Now, it's time to
actually push this live. Now, this part
is very easy, because all we're doing
now is just telling Shopify which theme
should be the live one. So, head into
your theme list and find the version
that we've been editing this whole time,
and then publish that one. And that's
literally it. The store that customers
see now is the one that we just built
with Claude. And your old theme just
drops down into the unpublished list.
It's still sitting right there if you
ever need it. Now, going forward, the
workflow is going to be the same every
single time you want to make a change.
Just duplicate whatever is currently
your live theme, edit the copy, and then
publish it when you are happy with the
changes, okay? Never, ever edit a live
theme directly. Make a duplicate copy of
it first, edit that copy, and then
publish that copy as the new live
version of the store. So, the store's
live, the products are loaded in, and
every order that we get from here on out
is going to flow straight into the
automated system that I mentioned
earlier. So, let's go ahead and take a
look at that now. So, this is the piece
that I've been teasing throughout,
right? The fulfillment side. It's the
part that actually determines whether
you can run this store or whether the
store runs you. Now, do you remember
when I said that the store that
buildyourstore.ai gave us earlier is
already wired up for fulfillment? Well,
that's AutoDS running in the background.
That is our fulfillment software, okay?
It's what sourced the products that got
loaded into your store in the first
place. And so, the pricing rules, the
supplier connections, all of that is
already sitting in there. We don't need
to set anything up from scratch because
AutoDS does it for us. So, let's go
ahead and pull up AutoDS really quick
and look at what's actually happening on
the back end. So, here are the products
that it imported when we first set up
the store. Now, if I wanted to add more
products, for example, there is a
marketplace right here with an enormous
amount of products that are already
lined up. I can filter by category, I
can sort by best sellers or fastest
shipping, or just search a product
directly if I already know what I want
to sell. So, let's just say, for
example, that I want to sell something
specific, like I saw a product a drop
shipping product on TikTok Shop or
whatever that's hot, and I want to start
selling that product on my store. So,
I'm going to search for that product
example, and you'll see that each
listing shows me the item cost, the
shipping price, and the shipping and
processing time. And that last one, the
shipping and processing time, is the one
that matters a lot. If something takes a
long time to ship, I would say like over
a week, I would skip it no matter how
good it looks because that's exactly
when you start getting complaints and
refund requests from customers because
the item is taking way too long to get
delivered to them. And so, I'm looking
for something that is priced really
well, but also has a short shipping
time. And the great thing about AutoDS
is that, you know, good product photos
and a, you know, written description are
already done for me, too. And so, once I
find a product that I like, it's just a
one-click import straight into the
store, and it's already formatted for
the template that we just built with
Cloth. Also, if there's a product that I
want to sell on my store, but it's not
already sitting within the marketplace,
there's a sourcing request option, too,
over here. And what this does is I
basically tell AutoDS what I'm looking
for and their team goes and finds a
supplier for it, right? Usually with
better pricing and faster shipping than
if I were hunting for that product by
myself. And actually, you don't even
have to leave Claude to do any of this
because AutoDS is connected directly
inside of Claude now. And so, you can
just ask Claude to search for winning
products for you and it'll pull the
results straight from AutoDS without you
ever needing to open a new tab. It's the
same tool that we've been using this
entire video, but now we can use it to
find products for us, too. This is truly
revolutionary. But the real test, the
real test is what happens after someone
actually buys something, okay? And I'm
just going to place an order on the
store like a customer would. This
product right here looks pretty
interesting to me, so I'll go ahead and
check this one out and buy it. And
watch, the order shows up in AutoDS and
it gets sent straight to the supplier
automatically. You don't have to copy
over the order details into a supplier
website, you don't have to manually
enter the customer's address, or do any
of that stuff. It's all already done for
you. So, there you have it, okay? We
just got a real store live in minutes,
not weeks. And the store looks amazing.
We used Claude to take it from looking
like every other AI-built store out
there into something that actually looks
custom. And on the back end, every order
that comes in gets sourced and fulfilled
automatically with AutoDS without you
having to sit there and process it
manually. Hey, if you're serious about
starting one of these for yourself,
don't overthink it. Just go build the
store, get one product live, and just go
from there. You'll learn way more in one
weekend of actually doing it than by
watching another 10 videos like this
one. If this was helpful to you, go
ahead and drop a like down below. It
genuinely does help this video reach
more people. And let me know in the
comment section what you're building or
if you get stuck anywhere, I'd be happy
to help. Don't forget to subscribe for
more videos like this one on building
and running online businesses and thank
you so much for watching. I appreciate
you so much and as always, I will see
you again in the next one. Take care.