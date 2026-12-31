# @hosseeb — посты за 2026-12-31

Всего: 2

## 2026-12-30 17:26 UTC · цитата

Shit...

EF cryptographers claim they rederived the same attack the NSA found within a few weeks, working with open models. We can't know for sure this is the same attack the NSA found, but they seem to think it is.

If they're right, this is a huge update. Several important takeaways. 

* It seems just knowing that an attack exists is half the battle. The compute required to "look at all of cryptography and find a vulnerability" is probably orders of magnitude more than "find a practical classical attack on medium-sized ECC curves, we know one exists." Perhaps the latter is more tractable with non-frontier models than we thought. Important update for me. We don't really have a science for this concept yet--idea search costs--but we are going to have to now.

* The NSA disclosure's "PoW" was cheap. I doubt anyone at the NSA actually ran experiments to measure "if we disclose X bits of information, how long does it take for a swarm to rediscover this attack?" But if it was rediscovered in a few weeks, the PoW is lower than they probably intended. In the future, for situations like this, this might be exactly how disclosure is calibrated. 

* The EF is deliberately stopping short and not trying to optimize/hillclimb the attack. They have gotten the attack to just flip Pollard's rho (the best classical attack on ECC), and they stopped there; that's proof enough that this attack is real, but what they have is still not optimized enough to be usable in the real world. It's possible that's where all the compute actually has to go--optimizing the correct attack--to make it as scary as the NSA's attack? One hopes that's true, but it's hard to know at this stage.

* If they can do this, assume bad actors already have. The EF is doing pure research; they have no profit motive here. Well-resourced bad actors will do this because they actually intend to break keys.

Rapid cryptographic migration should feel even more urgent now. That is the correct update from this. If the EF got here in only a few weeks, then within another month the attack will be fully public to get picked apart by cryptographers and AIs everywhere.

If true, then whatever the NSA found is going to be in the public domain before long.

Prepare accordingly.

❤ 312 · 🔁 30 · 💬 29 · цитат 4 · просмотров 53266  
https://x.com/hosseeb/status/2138325903377862911

## 2026-12-30 17:52 UTC · ответ

@P3b7_ The EF explicitly said they are not trying to optimize the attack to make it practical. The NSA / bad actors absolutely are.

Once you get the key mathematical insight, optimizing and shaving down pesky constant factors is exactly what LLMs are unreasonably good at.

❤ 7 · 🔁 0 · 💬 1 · цитат 0 · просмотров 1176  
https://x.com/hosseeb/status/2138332490846875693
