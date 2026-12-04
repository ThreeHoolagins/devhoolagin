+++
date = '2026-12-03T21:25:22-07:00'
draft = false
title = 'Blog 7: The Death of Coding'
+++

Some real talk reader- coding is over. DHH has said it, Uncle Bob has relinquished it. Maybe not all coding by hand, maybe not all reading code, but the age of software engineer => coder is gone. 

Hell, some people would probably say that was never the job.

![Frieren Grave Scene](https://media1.tenor.com/m/-iUKhLt1KoUAAAAC/frieren-grave.gif)

Hi I'm Caleb and I have no real certification/formal education on this. This is an opinion piece! I've been catching up on a lot of the AI conversation while I've been between places and I think I'm turning a new leaf.

# Giving up on the thing I loved
In college I was originally going to go for an MCIS degree. This was my plan until my mother and uncle both pushed me to reach a little higher and enroll in engineering, especially since maths were always a strong place for me. It was in the Computer Engineering program at OSU that I first did any programming. I took Java I / Computer Science I and I was hooked. I loved the laying out of the logic, and later in my career after reading books like clean code and the pragmatic programmer I was even more in love with clean and reusable functions. 

At my most recent job I was still pretty AI skeptic. Frankly, I didn't give it an honest shot. I thought it was slop, and I thought I should be learning instead of having claude or cursor write code I didn't understand deeply. I was still searching for the high of being on top of my game at Paycom. And, I am *still* worried about the environmental impacts of Large Language Models.

But that was a problem- and my hesitance to learn the tools of the day and generally slow ramp up got me let go. I've grown from my understanding of this, and I've been taking steps to learn in the meantime, and approach my next job with a better attitude.

But in this learning, I have to give up programming. 

Not entirely, I think there is still some value, but at this point most things should be written by agents and thoroughly tested by you. Because 1 hour of coding and 2 days of verification is still less time than 3 days of coding and a couple hours of verification. And you get a better result because you've spent so much time QA'ing your workflow.

# What software engineering is becoming
It is my opinion that the role of software engineer is going to be changing rapidly as it already has been this year. System design, ownership, service boundaries and verification I think will become the new standards of an AI enabled engineer era.
No longer will engineer mean deeply knowing frameworks or coding languages. It will now expand to mean higher level design, ensuring that the system doesn't break. We will be designing elegant systems that are meant to be a garden that is tended to instead of a lego set that's slowly added to.

# What changed my mind
A really insightful piece from Theo, creator of T3Code and uploadthing, made the following video.

{{< youtube 434cG4g5KLE >}}

And I saw this and it really expanded my understanding. Especially the part where he talked about AI setting up custom testing scenarios to check assumptions in hand written code. Even if everything needs to be amazing, you should still churn out some slop.

# Why I wrote this
I've been seeing a lot of the same doomer posts- lots of "ai has killed the one thing I loved about engineering" and a lot of them have resonated with me. The problem with these videos is a lot of them stop there, or recommend a more niche place where ai isn't that good yet (I've seen systems programming a lot).

There is a lot to be excited about with this shift, and there's gonna be a lot of opportunity, but we have to let go of the past in order to have our hands clear to handle what's next.

# What I think should still be hand written
I think that there is still plenty to be written by hand and not handled by claude.

1. Documentation. Frankly some runbooks/standard processes are probably fine for it to be generated, but anything declarative should be written by you. If it's system behavior, customer expectations, etc, it should be you.
2. Tests. I think AI writes tests like a junior engineer, checking that the function actually executes the code it wrote, and not as you know it should function on a product level. Especially if AI will write the whole feature, you should place tests to ensure the behavior matches your expectations.
3. API Definitions. I don't think this is a need, but so that when working with other engineers it's clean, getting those agreed on and migration plans whenever API agreements change is good.
4. Communication with teammates. I've seen some people automate this; if you are prone to unclear questions or quick to talk unprofessionally, it may be worth running your answers through claude to filter. However as a general rule I think we should be humans talking to humans.

![Deku Scribbling Notes](https://media1.tenor.com/m/hph-YFUYCvUAAAAC/my-hero-academia-izuku.gif)

# Last thoughts
The death of programming is one I'm gonna mourn. Fighting over snake_case vs camelCase will forever be with me, along with clean code paradigms but times are changing and I think it's time I change with them too. I hope you find this helpful reader, and if this year has been hard on you enjoying your job, I hope you can take your time to grieve.

There is still art to be made, it just may no longer be your code.

\- Hool

p.s. if you have any thoughts on the topic I'd love to know! Shoot me an email at cbcunningham20@gmail.com.
