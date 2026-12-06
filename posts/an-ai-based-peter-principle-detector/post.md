# An AI based Peter Principle detector

A lot has been written about the use of LLMs in software engineering. Some of the stories that stand out to me are the comments that developers make about the way their companies deal with LLM use.

A lot of what I hear about this topic is that it seems that companies now measure results as the volume of lines written, number of tokens burned, how many tickets you process per minute, and then some.

## LLMs are automation support

It is important to realize that, while LLM's can be very useful in assisting with all sorts of things, they are not intelligent things, nor do they possess human qualities. 

I can (in a way) imagine that companies are desperate to go faster, to get somewhere first. And I can (in a way) also imagine that a company will try to use LLMs to speed up everything really. I wonder how many companies see this speed increase turn into a value increase as well.

## Consequences

This supernatural jump forwards these companies aim for comes at a real cost. People are getting fired or being asked to leave a company. Devs that remain are forced to use LLMs all day long, must handle too many PRs with thousands of code changes and are expected to go faster and faster.

It leaves developers, systems and eventually the company exposed to risks that might hurt their ability to create value long term.

There seems to be a blind trust in an automation system that generates PR's that seem to touch the entire code base multiple times a day. Perhaps it is because the code LLMs produce looks good (on the surface). Or perhaps it is simply overwhelming, forcing the company to blindly accept these changes in the hope that all will be well.

## Forced

I've read a lot of comments and rants from developers forced to work this way, or worse, forced to take responsibility for accepting these humongous PRs. They know it isn't right but feel there is real pressure to go with the flow. Either you are with the program, or out of the program.

Devs report that they are pressured all day to get on the LLM train. there is no time to understand anything, there is no need to review things. There is no reason to question anything or learn new things. All that matters is LOC and tokens burned.

## Coding these days

To be clear, I am not suggesting that LLMs are the devil's incarnation. Nor am I suggesting that we cannot extract value from the use of LLMs. They are very useful for exploration, for specs, for planning, for code, but only if a human being (with some experience) takes responsibility.

However, it seems we are willing to throw everything we learned regarding good software practices overboard. Processes to ensure that humans making mistakes are minimized are ignored. As if automation never fails.

In what universe is a PR with changes to the entire code base ok? It doesn't matter if it is correctly implemented or not. It suggests to me that the code base wasn't thought out well in the first place. It tells me that writing lines of code was more important than understanding what problem needed solving, or how it ought to be solved. 

There is an incredible waste in this process. Yes, you can produce 100x more lines of code per time unit. Nobody seems to ask why you would need 100x as many code lines in the first place. We are happily burning tokens, because we can.

I've done it as well (I'm no saint), and in retrospect I don't think it solved anything important. For small things I guess it is fine, but in general, for any project of some size it is important that a dev takes responsibility for the entire project, not just for some shallow review on aspects of it.
 
Obviously, us mere mortals cannot deal with this complexity or volume. Our brains aren't wired for it. As a result, we accept defeat and accept that bragging about writing 10K lines a day is now the new normal.

## The problem

To me, the situation described above, is the result of another problem. A problem that has probably been there from the start, even before LLMs were introduced. I'm talking about those companies and managers responsible for this mess. If a company is willing to lose control at this unprecedented level, it makes me wonder if they ever had any control over what they delivered.

If you believe software is a solved problem or if you think that ChatGPT gives you better advice than your own software team. If you think you know that A is better than B, simply because ChatGPT tells you it is, then perhaps you are the problem. 

If you measure the success of your company or your software team against LOC and burned tokens. If no one really worries or cares about code quality, simplicity or delivering value, then perhaps that is the real problem.

Think about it this way. Yesterday I decided to create a new digital bank. It does everything a normal bank does too. But hey, it is written in Rust using Claude, so it is a better bank, a more efficient bank. Why don't you open a bank account with me and put your salary and savings in my bank? 

No worries, it is a great bank. My LLM says so and it has written 100,000 unit tests that prove that the code is perfect. Your money is safe with me. 

Now ask yourself. Would be willing to place your savings in that bank?

## Outsourcing your brain is a bad idea

I've heard developers say that they work with colleagues who do not know things anymore. They have outsourced their brain to an LLM. Or managers that tell developers how to solve a problem, because their chat LLM had figured it all out. 

It is ok to use (smart) automation to improve your workflows or the work that you do. It is ok to have an automation assistant that can help you think about things you missed, things you might improve. It is perfectly fine to have an LLM review your code, show you code examples, ask you questions about things you want to accomplish, thus helping you to do a better job. You might even let it help with some code here and there.

Personally, I think it is not ok to outsource your brain, allow automation to deliver 10K lines of code a day, and you having to accept those lines on a hail Mary. A code base that requires that many changes every day, is perhaps a code base that isn't really solving a problem. It may be a code base that was built by something or someone that didn't have a clue in the first place. And yes, I've been there, and I've done that too.

I'm coming back from that, and I am now trying to take control once more, without denying myself the upside of using an LLM to assist me in the process of ideation and creation. I am forcing the LLM to become an assistant. Not to replacement for me or my brain.

## Peter principle detector

Perhaps that is what an LLM is best at. It can detect managers in companies that are in over their head. Managers that truly believe an automation tool is the answer to all their prayers. And that all the learnings and processes thought out for better software development are not relevant anymore. Teamwork, team discussions, its all inefficient and irrelevant it seems.

Managers that assume that an LLM, perhaps because it can use written language, actually knows what it is talking about. And that it truly improves productivity, because 10K lines right? 

And because of that, they are willing to base decisions for the company on the believe that the LLM is smarter than the human being that is responsible for the work that needs doing. It may give some results early on, but I cannot help but feel it is an expensive and potentially disastrous path on the long run.

I guess that is a novel side effect of an LLM. If used unresponsible, perhaps it could be a reasonably effective Peter Principle detector?

#best_practices #software_processes #Peter_Principle #LLM



