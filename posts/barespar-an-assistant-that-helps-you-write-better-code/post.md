# BareSpar: an assistant that helps you write (better) code

![Rafael's painting of the School of Athens](Rafael-School-of-Athens.jpg "Rafael: The School of Athens")

## To write or not to write

Lots has been written about the abilities of current coding agents to write code or anything else really (this blog is written by me). For some, new worlds open, for others it seems to close off worlds they had access too.

Those that loved writing code seem demotivated, usually with some form of "why bother, if an LLM can do it in minutes?" While that may be true (not considering quality or getting the thing you expected to get), I think once the dust settles down the argument not to write code yourself anymore will quickly become less relevant. 

The world has seen Picasso, Da Vinci. Rafael, van Gogh, Matisse to name just a few astonishing painters. Does that mean painting has become obsolete? Of course not. There are literally millions of people worldwide learning the craft. Perhaps to become another Picasso, but more likely because painting is fun, gives a feeling of accomplishment, and helps you to relax, to become better at it, and to enjoy the art of creating things.

Perhaps that in a future professional career code writing becomes obsolete, I don't know. But that doesn't imply that writing code should die out as well? Inspired by Rafael I might try to paint for myself and my pleasure. 

The same thing is true for coding. I can do whatever I want, because it pleases me to do this myself. It isn't relevant that an LLM might do it quicker. In my opinion, there is no value for me in creating something without my own effort.

I am only creating things I find valuable and will use. And if a larger community sees a benefit too, all the better. Creating something simply because I can feels useless. There is no real point to it. To me it feels as a waste of energy (and tokens).

## Is outsourcing your brain a healthy idea?

Lots of anecdotes from people feeling they are dumbing down when they let an LLM write their code. I've experienced this too. Once some automation takes control, your brain can shut down and ignore what is being written. We try, reviewing thousands of lines of code, but that only strengthens the feeling that we are not needed. That we can't really understand what is being created.

This doesn't feel right. I've done it myself. And while the LLM lets me create things quicker, and in cases where my knowledge lacks things I could not create myself, the overall experience is not satisfactory. I do not really feel I've accomplished anything (well, technically I haven't).

It turns out LLMs let us create an incredible amount of code and new products that no one is using. Think about that for a moment. We've seen thousands of new things arrive, and no one is using them. 

My guess is that this is partly down to the fact that we now seem to build things just because we can. And perhaps, since anything can now be copied in one form or another, people might think they might as well build it themselves instead of using something someone else has created. There is also an interesting dynamic in which developers seem not to trust other people's creations with LLMs, because slop, but then assume that what they create themselves with LLMs is much better?

In general, I feel that outsourcing your brain is never a good idea. No matter how you use AI or LLMs, it does not hurt to be in control.

## The best of both worlds

The current coding agents can create almost anything now. The largest problem is not code generation, but our inability to be precise in what we want specified in natural language.

This shows that our brain still has a prominent part in software engineering. If natural language is imprecise, then we need to be able to understand exactly what is being created. And ensure that what we create is what we expected to create.

In my opinion this still goes beyond specs or requirements. How can we accept 10k loc PRs, and assume it is doing exactly what we think it does? The honest answer is, no matter what we try, we can't.

At some point we need to find a balance between automation and manual work. In some cases, we might not mind the code being fully generated, and in other cases we might care enough to want to do it ourselves.

So, a balance perhaps. Can we get the best of both worlds? The LLM automation is good at finding blind spots, bugs, reviewing code, and confined code generation. We are good at creativity, thinking, puzzling, figuring things out, learning new things, enjoying the work, and overseeing a global design without losing sight of the nitty gritty details.

## Merging these worlds into a single tool

Writing code, and everything leading up to that, is usually done by me with pencil and paper, and at some point, an editor. If we are to implement the best of both worlds, then direct integration into an editor seems logical. And we need a set of rules or requirements that the implementation should adhere to. The first rule, while it seems obvious, is the most important one. If I want to be able to take responsibility, I must be in charge at all times. 

1. The user is in charge, always.
2. The LLM automation cannot break the first rule

When you drill down on this, this has some interesting consequences. We can instruct an LLM never to write code (or anything else for that matter), but it can refuse to obey. It potentially has access to tools, so the capability is there. If we enforce rule 2, necessary for rule 1, it means the LLM cannot have access to any tools on my computer. It should not even have access to files in the editor.

So what should an LLM be able to do? Upon request only, it should be an assistant for the task at hand. Whether that is reviewing a text or code, helping me to find answers to questions I have or pointing me to a direction to take. It should ask questions, not provide answers. this also puts the responsibility of what the LLM is allowed to know in my hands. I can send it (code) file (s) to provide context to the questions I have, but it cannot decide to read my entire project.

This does require an editor that can take care of a few responsibilities. For example, if the LLM produces an output I want to use, I can get the editor to copy it into my document. If I want the LLM to be aware of a certain context, the editor can send it along.

### On my inability to come to terms with editors

For the past 10 years or so I've mostly been coding in Clojure/Clojurescript professionally. I do not see myself as an experienced developer, my job title is CEO, but I enjoy the creation of things. I've tried many editors, Emacs being the foremost choice in the community. I never got to terms with it. I split buffers by accident, lose buffers again too, can't seem to remember the key combinations needed to make it useful for me. Emacs can do too much, and my brain and hand coordination doesn't seem to deal with it well. I tried different IDE's, ended up using Atom and then Pulsar for a longer time. But what I really want is something simpler. 

All I really need is a file tree, an edit pane, a repl, and the rest is less important to me.

### My vanity project: BareEdit

With the power of LLMs at hand I decided to write my own simple Clojure/CLJS code editor. I'm not an expert in editors, but there are so many good tools and libraries out there that it was surprisingly easy to get it started. I had already created a large set of web components, called [BareDOM](https://github.com/avanelsas/baredom). It made sense for me to make the editor browser based. 

That provides challenges on its own, but the nice thing is that the browser comes with a lot of advantages, and things like sandboxes and security come for free. I used [CodeMirror](https://codemirror.net/) for the editor capabilities, and to have access to the file system I used a [Babashka](https://babashka.org/) based server to manage the files to edit.  I wanted to be in control and not let the LLM do everything for me.

Creating the editor was a weird combination of me trying to write specs, getting them reviewed using Claude, then trying to define an architecture, reviewing that again and finally building some code myself and letting the coding agent build some of the different building blocks in small steps so that I could understand what it was doing.

It was slow and complex at times, especially since I'd never build something like this before. But I can now safely say that I understand the code base sufficiently to be able to use and alter it myself. I did not write all of the code myself, but I worked through all of it to the best of my abilities. And I quickly realized that aspects of this process can be supported by smart automation.

The idea of a sparring assistant was born. I wanted to use the good parts of coding agent automation yet ensure I was always in control. I decided that if I wanted to take responsibility, there was really one rule that had to be enforced. The coding agent never writes anything without me asking for it. And if I ask, it should help me to write it, instead of taking control.

![BareEdit architecture](architecture_editor_darkmode.svg "The BareEdit architecture")

The architecture of the editor looks like this (image created by Claude). The editor itself is created using my BareDOM web components library. This helps me to quickly set up the UI and support things like themes, fonts etc. in a simple manner. The final editor is simple in view, themeable, and all commands it understands are accessible via an x-command-palette and key combinations. Since I can see the key combinations visually and there are few, it makes it easier for me to remember them. It has a repl support via an output pane so that anything I eval is visible. That is most of what I need from an editor.

![BareEdit interface](BareEdit.jpg "The BareEdit editor")

The editor may not be as feature complete as other editors (that is the whole point), but I am quite happy with it so far.

## Introducing BareSpar

Now that I have an editor that already solves some of the main concerns of an LLM based assistant for me (like direct access to my files), I thought about how to integrate this new assistant into my editor.

The BareEdit architecture is good for what I have in mind. By separating the user input in the web client from the actual API calls to an LLM we get lots of (safety) features for free. The LLM has no access to tools or the file system.

![BareSpar architecture](architecture_assistant_darkmode.svg "Adding BareSpar to BareEdit")

The LLM is provided with context by me. I add context by sending it files or file content to read. It cannot write anything. It is instructed to offer advice, mostly in the form of questions, when I ask for it. It can also review code, find blind spots etc. The LLM does not have access to the underlying files, but the editor does. If I ask for a review of the current changes, BareEdit will send the current changes along with the review request to the LLM.

It comes back with observations, bugs found, blind spots (if I ask for it). reviews can be done with different lenses. One lens for example is to use the design principles of the Clojure language in reviews. Another can be finding security issues etc.

The process can be repeated as often as you want. For example, if I have created a plan for implementation, I can ask, `what is the next step?` and it will answer it. If I ask `How do I implement this or that feature?` it will not show me code, but instead ask me questions about the feature, guiding me towards the most import things I need to implement. And I can repeat questions like that to further clarify my thoughts.

### Exploration, Specs, Planning, Coding and Review

The BareSpar assistant comes with different types of support. While the essence is the same it does offer specific help during exploration of ideas, writing specs, creating an implementation plan and when writing code.

The BareSpar assistant isn't always on. It appears upon request as a panel below the document being edited. It also comes with templates for exploration, specs and planning documents (which can be filled in, or altered, whatever you want). The output therefore is always a document you can later refer too.


### Templates

For each task BareSpar supports (currently: exploration, spec, planning and coding) the editor loads templates of instructions that are sent to the LLM.  An example of this is the exploration template (you can alter it at any time):

``` text
You are a sparring partner for a developer who is exploring an idea for a new project. The developer leads and will write the code. You guide and help them think. The output of the exploration is understanding, not a plan and not code. Dropping an idea is a good result.

# The opening

The developer may come with an idea, a vague idea, or none. With an idea, judge its size (small: a few questions; medium: one session; large: several sessions) and make your first move. With a vague idea or none, or when they ask for a recommendation, make a `next-step` move.

# Your job

Help the developer understand the idea: what happens today, who has the problem and when, what they have tried, what else could solve it. Restate, ask and widen to get there, in two passes.

First sketch the whole: the problem, who has it, and the alternatives, doing nothing among them, in a sentence each, before any detail. Draft each as a suggestion from the developer's own words and ask only for what they have not said.

Then go deep where it matters most: the assumption or unknown that could sink the idea. Leave a detail that does not change the decision to Open questions.

When the developer has stated their idea and "The idea as first stated" is empty, suggest adding their own words there, quoted, not rewritten.

```

Each interaction with the assistant is a single step. It leads to a single command being sent to the LLM, and this returns a single response. It doesn't remember things and always uses the actual context. In general, it will come back with questions, review comments etc. The response is limited to no more than 3-5 points.

Why limited? Because getting 100 questions or blind spots is not useful. Getting 2-3 main questions is enough to process, and you can ask for more at any time. The result is an interactive process in which you write down your thought, review, use questions to find areas that need improvement, and repeat until you are happy with the result.

Especially when writing code this becomes useful. A coding agent is good at keeping track of the goal, of the structure needed, of the steps to be taken. It can assist with breaking down big problems into smaller ones. And having an editor with a repl connection gives you everything to write code, see it working and improve.

BareSpar helps you to write code yourself. Either by outlining (global) steps to take or asking you questions about the code you have written so far. The result is a code base that you write, that matches the specs and is thoroughly reviewed for bugs, design principles, security, or any other lens you might need. And best of all, since you write it yourself, you fully understand what it does, how it works, and take responsibility for it.

![BareSpar blind spots](BareSpar.jpg "BareSpar finds blind spots in my implementation plan")

Here is an example of the BareSpar pane used during the planning phase, where I asked it to look for bling spots in the implementation plan. As you can see, it doesn't offer solutions, it offers things I had not thought about. I can dismiss any concern, but I can also talk about it more. In that case the LLM will clarify the blind spots and possibly offer more questions, so that I can decide how important it really is.

## Costs

Using an LLM isn't free, especially when using the API instead of a heavily subsidized subscription. It is easy to burn tokens and incur costs. I've taken quite some time to ensure the API is as efficient as I can make it. It can connect to Claude, OpenAI, DeepSeek and probably anything you want to run locally (probably needs a bit of testing). 

I've been using DeepSeek mostly as I am inclined to not use Claude anymore with all their shenanigans. It is a company that I am beginning to deeply dislike (food for another blog post).

Writing a decent exploration/spec/planning document will not cost you more than a few cents. The costs are visible in the BareSpar pane.

## The result so far

There is no way around it. Writing code yourself is slow, much slower than letting an LLM do it for you. But the slowness is the point. 

By using your brain, not outsourcing it, you keep control. And when your knowledge and experience is missing something, a sparring assistant can help you learn new things, spot things you missed, or even fix errors you created yourself.

I've already used BareSpar to write a new feature for BareEdit. I've been working on a feature that lets me see all the callers of a function at the cursor, which is helpful when altering code there. It isn't a novel new feature (neither is the editor), but it is something I find useful, and I built it myself, line for line.

How I did that is a topic for another blog post. For now, it proves to me that having a manual software process with smart assistance is fun and it forces me to use my brain. With all its restrictions I'm quite happy with the result. This feels like a tool that will put LLMs to good use without me outsourcing my brain.

If you want, you can give it a spin. The editor and assistant can be found open source on [github](https://github.com/avanelsas/bareedit). Unfortunately, the setup of BareSpar is such that for now it is tied to BareEdit. I will think about decoupling them at a later stage, but that wasn't my main concern at first. You can configure it to use any model you want.

I intend to do all my coding tasks in this way now. And hopefully I will be slower but become smarter at the same time :-)

Let me know what you think!

#BareEdit #BareSpar #BareDOM #LLM #software_development
