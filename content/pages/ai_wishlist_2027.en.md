---
title: "I Can't Think of a New Year's Resolution for 2027, So Here's a Bunch of Stuff I'd Like AI to Hurry Up and Make"
description: "After a year of handing development over to AI, here's what I'd like someone to build, from a ramen shop simulator and a laundry folder to a space elevator."
date: '2027-01-01'
tags:
  - Essay
  - ChatGPT
---

At the start of 2026 I was saying things like, “Maybe it's time I gave GitHub Copilot a try.” Finally.

By the end of the year, on a product I build in my spare time, I'd automated everything from working out the requirements to implementation and merging. After the merge comes deployment. After deployment, actually run the thing, see how it behaves, check the logs. I'd automated that too. Somewhere along the way my little side project had turned into a software factory.

Now, what was last year's resolution again? I don't remember, but it was probably the usual “I should put a little more work out there...” A year later, producing that output costs practically nothing. Can I go with “put a little more work out there” again this year? How much of what do I have to put where to tick that one off?

So what do I do in 2027? Am I finally going to get singularitied? If the singularity arrives and my line of work disappears, should I be looking for a new job? Then again, even after automating all that, I have a feeling my job's going to be around for a while. Well? Which is it?

...I can't think of a resolution. So I might as well write down some things I'd like AI to hurry up and make. This one's looking about five times as long as usual. I haven't got much of a thesis, so expect me to wander.

## I have a feeling my job isn't going away

If getting singularitied is an option, I'd honestly like to get singularitied.

I took up programming because it was the closest thing I could find to world domination. I keep doing it because what I can do, what I want to do, and what people want me to do happen to line up.

And now there's AI. I never thought I'd live to see “a program that writes programs.” But there it is.

Which means I can finally make all that stuff I've always wanted. Hooray!

Reality, however, is cruel. We have a hell of a time putting what we want into words. If we could do that, life would be a lot easier.

What did it mean to ask a computer to do something in the first place? Go all the way back to a Turing machine. It reads the symbol in the square it currently occupies on a tape. That symbol and its current state determine what it writes, which way it moves, and which state it enters next. That's the sort of machine we're talking about.

Back to a computer a bit closer to hand. Say I want to add the values at two memory locations and put the result somewhere else. Here's just the part that adds two 32-bit integers, in x86-64 assembly.

```asm
.intel_syntax noprefix
mov eax, DWORD PTR [rip + left]     # load left into a register
add eax, DWORD PTR [rip + right]    # add the value of right
mov DWORD PTR [rip + result], eax   # store the sum in result
```

Add, store, move on to the next instruction. What I plan to do with the sum is none of the CPU's business.

Move up a level and we get to write a formula as a formula. Take compound interest. Let's say the principal is 100,000 yen and interest compounds once a year. Enter the number of years and the annual rate (as a percentage), in that order, and print the final balance in yen. In Fortran it looks like this.

```fortran
program compound_interest
  use iso_fortran_env, only: real64
  implicit none
  integer :: years
  real(real64) :: rate, total

  read (*, *) years
  read (*, *) rate
  total = 100000 * (1 + rate / 100) ** years
  print '(F0.2)', total
end program compound_interest
```

These days we can be a little more casual about it. Here's the Ruby.

```ruby
years = Integer(gets)
rate = Float(gets)
total = 100_000 * (1 + rate / 100) ** years
puts format("%.2f", total)
```

Now, if I tell AI “I want to calculate compound interest,” it'll probably give me something that runs. Hang on, though. When did we settle on 100,000 yen? Who said the interest compounds once a year?

I did, a minute ago, when I said “let's say.” What about the rest? The number of years? Oh, I'd like to enter that. The rate too, come to think of it. And do I just want the interest earned? No, I want to know how much I'll have altogether.

Talk it through and we finally get those four lines. “Let me enter the years.” “Let me enter the rate.” “Tell me the balance including interest.” None of those three things was in “I want to calculate compound interest.”

Sure, today's AI can do reasonably well with just that. It isn't perfect, though. If it were, it ought to give me the best possible answer to this exchange.

“What do you want to eat today?”  
“Anything, really. Maybe something light.”  
“How about chilled Chinese noodles?”

My friend. It's winter.

Anyway, what I want to do as a working programmer is what I've always wanted to do: make some part of someone's work go more smoothly. That hasn't changed much.

Take task lists. We went from keeping them in Excel to Trac and Redmine, and projects got easier to manage. Now AI's arrived. Has the task manager of my dreams appeared yet? It has not.

Fair enough. Nobody knows what the thing looks like.

So, building systems to solve customers' problems. Looks like this job is going to be around for a while. Pity.

## I've got a mountain of things I want to build, and even with AI I still can't build them

My personal project kakitsuke, an online bookmark and note-taking tool, is in the home stretch before release.

That one started with “I want my ideal online bookmarking tool.” I got into ontologies and knowledge graphs, found myself asking what a search engine even *is*, and spent time thinking about category-based web directories. All I wanted was a bookmark tool. Quite the scenic route.

The day I can say “I want my ideal online bookmarking tool” and AI pops one out for me still feels some way off.

Meanwhile there's a whole pile of tools I haven't even started on. Plenty have names. That's about all they have.

Take Kasai. An “integrated household information display” I want by the front door. Shared family calendar, message board. Everyone's schedule and where they are right now. The shopping list, notices from daycare. It's by the door, so I want the weather and the time. Is the bus nearly at our stop? When's the next train at the nearest station? I'd like to be able to read and operate the whole thing from LINE.

Which brings us back to “What do you want to eat today?” I'd like Kasai to check the local supermarket flyers, look at what we've eaten over the past two weeks, and figure out what to eat next. Taking the daycare lunch menu into account, obviously.

The ramen shop simulator? I don't see how I'm going to pull that one off. What I want to do is simple. I've already worked out the game logic and the selling point.

You go to the noodle maker, pick the cutter size and the flour. Choose the stock and the seasoning base, then the toppings and the aromatic oil. Pick a bowl and the game shows you a photorealistic video of the ramen you dreamed up. I just want to see my bowl of ramen.

Hellish problem number one. I can't generate the video on the client. Generate it all in advance, then? From noodles to bowls, the combinations have already gone kaboom.

I've designed the scoring logic, how a bowl gets evaluated, the player's progression loop. But the actual numbers. How many points *should* a standard bowl of chūka soba get? And how many for Nakamoto's Hokkyoku Yasai? That's hellish problem number two.

Of course AI will give me possible solutions. It'll suggest ways to go about it. No guarantee that I, the human in this arrangement, will understand them.

There's more. ActiveWorkflow, which uses context to configure forms and fill them in for you. 伺が2.0, a smart assistant with a persona built into your earpiece. Today's BGM, a fully automatic DJ.

...I've been saying there's a mountain of things I want to build, but mostly I'd just like to be a user of these things. Somehow nobody ever releases them.

Developer tools too. Let me model something in a GUI with a UML class diagram, turn that into a decent ER diagram, then generate the migration files. I'll write my data constraints in plain language. Generate the OCL constraints from that, run the structural checks and formal proofs, and if everything passes, generate the implementation on the DataMapper side.

When do I get that dream CASE tool I pictured all those years ago? I would like to use it immediately. Please hand it over.

Back when I was young and wanted to take over the world, the foundation I had in mind was a system called KISOS. A distributed OS for sharing computing resources. Products running it would come together and behave as a single swarm. The swarm as a whole would supply the computation and the experience of using it. I'd still like to build that someday.

Incidentally, if I tell AI I want to build KISOS, it gives the matter a great deal of thought and eventually tells me to start by deciding on the minimum spec for a node.

That's the hard part... Apparently I should give up on the H8.

## I want way too many things, and even better AI probably won't get them for me

I occasionally post on X that I'd like some money. What I actually want is all the stuff that makes me think, “Wouldn't life be easier if it worked like this?” If I'm honest, I work so I can take even one step closer to that.

My steps are very small, mind you.

What would I like, for instance?

A shop where three rice balls add up to a complete meal. Somebody please open one. The name is KANZEN NIGIRI.

Rice ball number one, TANPAKU, handles protein. Rice cooked in salmon stock, with tuna and edamame. Or rolled omelet. Number two, MINERARU: whitebait and komatsuna greens, maybe, or sakura shrimp and green laver. Number three, BITAMIN, brings in bell peppers and mushrooms.

Pick one of each and three make a complete meal. I'd like to be a customer at that rice ball shop.

How much longer must humanity fold laundry? We've pretty much automated washing and drying. Then the dry clothes come out and a human still has to fold them.

So I want a laundry folder. One that fits in a home, please. A size smaller than a Kanta-kun clothes dryer, at least.

I casually asked AI about it. It said it would like an extremely capable robot arm and some wonderful AI. Sounds like we're in for a wait.

I'd like robotaxis too. Waymo, GO, and Nihon Kotsu are aiming to run fully driverless taxis in Tokyo in 2027. Tokyo first, then. [GO's announcement](https://goinc.jp/news/pr/2026/09/15/6pzjypdxzuza8kawb2ocfg/)

I want a robotaxi that'll come get me wherever I call it, in every last corner of Japan. It'd ease some of the pain of commuting and, above all, make getting around the countryside a lot easier. Imagine sightseeing and being able to go a little farther without worrying about how you'll get back. When's that going to reach the whole country, I wonder?

Come to think of it, how would the communications side work with all those robotaxis running nationwide? I suspect we may have to wait until something like NTT's IOWN network is available all over Japan. That sounds a way off too.

On a slightly smaller scale, I'd like smart utility poles. Charging and communications hubs for drones, complete with a communications standard for self-maintenance. I'd like those, and the changes to aviation law to go with them, to hurry up and happen.

Drones would fly all over town and recharge themselves at the poles. In flight they'd talk in real time to antennas on the poles. The driverless cars from a minute ago could use the same antennas, of course. With all that in place, it gets a lot easier to change everyday life by building applications around drones. That takes care of a good chunk of the last-mile problem.

Take the laundry again. Put it in a small cardboard box and send it off to the cleaners by drone. The shop washes it and folds it. A drone brings it right back to your door. There's a drone port out front with a rain cover. I think we could probably get that far.

Here I was asking for a machine to fold laundry. In principle, couldn't we get rid of the washing machine altogether?

That reminds me of the “semiautomatic cooker” I thought up in college. Stir-fry, grill, deep-fry. A machine you could program to do the actual cooking with heat. Why *semi*automatic? Because asking a machine to prep the ingredients too was an awfully tall order.

But suppose that drone starts coming round. A factory can prep the ingredients and fly them out to each household as a meal kit. Pop the ingredients into the semiautomatic cooker and do the frying or grilling at home. That could change the shape of home cooking quite a bit.

And of course we mustn't forget the space elevator and the space-based solar power station. Generate solar power in space, beam it back to Earth by microwave. Fine. How do we get the materials for the power station up into orbit? I have a feeling we're going to want a space elevator for that.

If we got it working, I reckon it'd take care of a fair chunk of our energy problems. When, though? That's one very high bar.

Closer to home, I'd like better drugs for Ewing sarcoma and neuroblastoma to come along soon. It's hard to think of kids having such a rough time with those illnesses.

It'd be nice if AI got good enough that everything I've been rambling about here could happen in short order. Ideally I'd like the lot by the year after next.

Somebody please hurry up and use AI to make all this stuff. I'm begging you.

## In closing

Well, that was a lot of rambling. There's plenty I want and plenty I want to make, and there's only so much I can do.

I'll keep moving this year, one step at a time. It's my yakudoshi, my unlucky year, after all. Better watch my step.
