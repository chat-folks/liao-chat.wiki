aeto - Last Tuesday at 12:14 PM
i’m a #general maximist
channels can be created but they should be reduced as well based on volume

danpark - Last Tuesday at 12:14 PM
perrsonally like divvying it up to different channels becuse then we can have multiple convos going at the same time...
and i agree for the most part of reducing channels, but i think you should also use the channels as we need instead of putting everything into general and then saying we should remove all channels

tom - Last Tuesday at 1:58 PM
if discord had threaded convos I think 1 channel would be best
Daniel - Last Tuesday at 1:58 PM
potentailly but i don't know about you guys but we don't really use threads too often at work unless there's a lot of issues going on at once(edited)
tom - Last Tuesday at 1:58 PM
otherwise I think you kinda need to have multiple channels like DP says
i don't need multiple channels when I'm actively monitoring
but it's really nice when I can only check once or twice a day
aeto - Last Tuesday at 2:00 PM
yh this is assuming we all want to keep up with all conversations
if not then one channel
tom - Last Tuesday at 2:01 PM
i get fomo if I don't keep up with everything
Lol

Daniel - Last Tuesday at 2:01 PM
we tried one channel and it didn't work well in discord. we agreed multiple channels worked well :stuck_out_tongue:
even when we had threads on slack we didn't use it much
tom - Last Tuesday at 2:03 PM
yeah, that's true
what you really want is to like
ad-hoc fork a room
and have your forks automatically disappear after a certain amount of inactivity
because slack threads feel like a very different experience from a normal chatroom

Blarghvark - Last Tuesday at 2:24 PM
I’m still confused by what this experience is supposed to do? You have a single chat room that forks automatically to different conversations based on AI. Even taking the assumption that you can do that accurately, you also want to predict intent and interest in the forks and determine if you get messages based on that

tom - Last Tuesday at 2:26 PM
so basically threaded conversations but the whole room
but with some AI around creation/deletion of threads
personally I'd think that step 1 is manual threads

tom - Last Tuesday at 2:36 PM
I'm imagining instead of genera, random, gaming, it's like
slack bros
> omg lets build a chat client
  > what language
  > why?
> cool book
...more

and then the feed is like
someone: hey guys, let's build a chat thing
someone else: good idea
> someone else has forked conversation to _chat-thing_

> someone else forked conversation from _slack-bros_
someone else: yeah I think chat blows and have a lot of good ideas how to fix it

Blarghvark - Last Tuesday at 2:47 PM
And back to channel Marxism
I like it
So, when you fork a thread, do you choose a topic name? I’d think so because how else do I determine if I want to read it
And what about recipients? Is it always everyone and public?

danpark - Last Tuesday at 3:00 PM
i had a rough idea but would love to hear everyone elses.
tom - Last Tuesday at 3:02 PM
I think yes, yes, and yes

Blarghvark - Last Tuesday at 3:03 PM
And how do you view and jump into/out of threads?

tom - Last Tuesday at 3:03 PM
then, if you're an interested participant you can click over (or expand it inline), and if you don't care you just ignore it

Blarghvark - Last Tuesday at 3:04 PM
How do you handle synchronous conversations inline?

danpark - Last Tuesday at 3:05 PM
in your ui @tom  would opening up a thread/fork open up a new window / a new section of the UI?

Blarghvark - Last Tuesday at 3:05 PM
I think DP is going where I was thinking

danpark - Last Tuesday at 3:06 PM
and could you fork an already forked convo?(edited)

Blarghvark - Last Tuesday at 3:06 PM
How do you handle the threaded nature with the fact that messages are intertwined and on different timings
Side note, if you do end up building this, I’m happy to help with UI/UX/PM stuff since I think everyone else has dev covered lol
Kind of why I’m asking the questions I am

tom - Last Tuesday at 3:18 PM
you could fork an already forked convo
i think you'd have the option of either inline in the current convo or new window
new window as default
inline gets messy but can be useful for checking real quick what the first few messages are

aeto - Last Tuesday at 3:19 PM
inline could potentially have a preview, but you would need to fork to a new section for the meat of it
tom - Last Tuesday at 3:19 PM
yeah
aeto - Last Tuesday at 3:19 PM
as well as participate
tom - Last Tuesday at 3:19 PM
that's the thing I don't like about slacks threads
that they feel like they only exist inline
which gets hard to follow
Blarghvark - Last Tuesday at 3:23 PM
So it is like a thread view, where any message can become its own recursive thread view
Kind of like a file system
Where messages are files but you can have folders too?
How do forks get integrated into the flow of a conversation within a thread view? Do they stay at the the time stamp of the fork, or if new messages come in, does the fork get bubbled up to the top? If it stays at the original time stamp, how do I keep up with new messages? If it gets bubbled up to the top, how does that help with the goal of being able to ignore things I don’t want to see and keeping the flow/context of the conversation?
tom - Last Tuesday at 3:32 PM
i think the fork, on the initial thread, stays at the timestamp where it was forked
i think on the sidebar, most recent conversations are displayed (maybe flattened?) ordered by recency
that could be a little rough because you might get a lot of visual noise
i think figuring out a good view of the heirarchy of conversations but also what's recent is critical
don't know the best way to do that
there might be a panel off of any conversation that just links out to the next level deeper, ordered by most recent child message
because stuff will get really nested if we're encouraging forking
but you don't really care about the parent (unless you do for catch-up purposes)
so maybe it's just flat
problem if it's flat is you're gonna end up with like
slack boys
> whats up
> asdf
> chili
> uhh
because people probably aren't going to put a lot of effort into titles if you're forking all the time
brandon - Last Tuesday at 5:57 PM
wow. I missed this entire thing.
