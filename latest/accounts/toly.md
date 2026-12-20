# @toly — посты за 2026-12-20

Всего: 57

## 2026-12-19 12:56 UTC · ответ

@dj_d_sol I haven’t been able to yet prove it’s cleaner then lean

❤ 19 · 🔁 0 · 💬 6 · цитат 2 · просмотров 5448  
https://x.com/toly/status/2134271621410222419

## 2026-12-19 12:59 UTC · репост

RT @nykdotdev: Stress-tested Transaction v2 + ML-DSA-44 on live edgenet this morning to find the actual limits.

A few things I ran into:
-…

❤ 0 · 🔁 9 · 💬 0 · цитат 0 · просмотров 14840  
https://x.com/toly/status/2134272382441587060

## 2026-12-19 13:04 UTC · ответ

@lvboudre @deanmlittle You can easily be the decider if you can convince validators to take your code instead of or along with Anza’s. 

The only way that happens is if your ideas aren’t terrible.  

Anza and fd and blueshift and mithril earned their reputation by repeatedly shipping code to validators

❤ 2 · 🔁 0 · 💬 2 · цитат 0 · просмотров 2145  
https://x.com/toly/status/2134273780570816652

## 2026-12-19 13:17 UTC · пост

Zeno’s Task Scheduler: 
  
  The rules agents should follow:

  1. Estimate every task in agent-hours, and write it down before starting. Anything under about 30 minutes, just do it.

  2. Bisect anything over about 2 hours:
     - Half 1 is a real, used simplifying lemma or abstraction that makes the rest easy, never a stub. If there's no natural simplifier, Half 1 is instead the
       riskiest piece, as a spike that lands as a real lemma.
     - Half 2 is the rest.

  3. Half 1 lands first: pushed the moment it passes the checks, before touching Half 2.

  4. Recurse:
     - re-estimate Half 2 once Half 1 is on main, and bisect it again if it's still big;
     - if Half 1 overruns, bisect Half 1.

  5. Checkpoints, not cancellation: at each budget boundary, the agent's own watchdog pushes whatever is green and re-estimates. Nothing is discarded.

  6. A log, ZTS.md, in each repo: each task, the first estimate, the split, actual time and lines per half, and the re-estimate after Half 1. That gives a predicted-versus-actual record, seeded with today's calibration: about 2x low for new frameworks, about 0.5–1x for threading an existing pattern.

❤ 90 · 🔁 7 · 💬 34 · цитат 3 · просмотров 34122  
https://x.com/toly/status/2134276855868084713

## 2026-12-19 13:27 UTC · ответ

@lvboudre @deanmlittle Then you you can build totally externally directly to devs without waiting for the client teams at all.

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 2075  
https://x.com/toly/status/2134279374736437550

## 2026-12-19 13:29 UTC · ответ

@lvboudre @deanmlittle What’s the actual blocker? Is there a gh issue somewhere? Or are you just venting?

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 2101  
https://x.com/toly/status/2134279902870618117

## 2026-12-19 13:31 UTC · пост

🤖🤖🤖

❤ 355 · 🔁 30 · 💬 8 · цитат 23 · просмотров 66115  
https://x.com/toly/status/2134280481512562726

## 2026-12-19 13:34 UTC · ответ

@lvboudre @deanmlittle Because high tps writes are hard, so it’s the highest priority problem that gets solved first and constrains everything else.  It’s 2000x more important to get writes right and as efficient as possible then reads.

❤ 0 · 🔁 0 · 💬 2 · цитат 0 · просмотров 2033  
https://x.com/toly/status/2134281321174511832

## 2026-12-19 13:37 UTC · ответ

@lvboudre @deanmlittle That’s an opportunity for you to solve it.  You can re index the data in the perfect way you think devs need it and sell it to them.

❤ 2 · 🔁 0 · 💬 4 · цитат 0 · просмотров 2118  
https://x.com/toly/status/2134281932615852163

## 2026-12-19 13:44 UTC · репост

RT @nykdotdev: spent a few days on solana edgenet testing post-quantum txs. 2 ML-DSA-44 signers fit in 8 kB, 3 don't (11,495 B). air-gapped…

❤ 0 · 🔁 8 · 💬 0 · цитат 0 · просмотров 13411  
https://x.com/toly/status/2134283813438243068

## 2026-12-19 13:45 UTC · репост

RT @fede_intern: Rattle by Anthropic is very similar to Concrete but I still believe Concrete is superior. I will try to finish Concrete as…

❤ 0 · 🔁 5 · 💬 0 · цитат 0 · просмотров 14375  
https://x.com/toly/status/2134283863576973640

## 2026-12-19 13:51 UTC · репост

RT @nykdotdev: Moved a full Solana wallet to post-quantum keys in one transaction on edgenet.

1 SOL, an SPL token and a Token-2022 token w…

❤ 0 · 🔁 9 · 💬 0 · цитат 0 · просмотров 14727  
https://x.com/toly/status/2134285470616215591

## 2026-12-19 13:51 UTC · ответ

@nykdotdev If it compressed we’d be in trouble

❤ 12 · 🔁 0 · 💬 4 · цитат 0 · просмотров 3211  
https://x.com/toly/status/2134285540145164364

## 2026-12-19 14:25 UTC · репост

RT @nykdotdev: Ran a second round of live Transaction v2 + ML-DSA-44 tests on Solana edgenet (SPL Token, Token-2022, Durable Nonces, cross-…

❤ 0 · 🔁 7 · 💬 0 · цитат 0 · просмотров 14759  
https://x.com/toly/status/2134294017538150705

## 2026-12-19 14:26 UTC · ответ

@nykdotdev Everything will be a pda eventually

❤ 12 · 🔁 2 · 💬 5 · цитат 1 · просмотров 3017  
https://x.com/toly/status/2134294372414095824

## 2026-12-19 14:35 UTC · ответ

@alexandr_wang 👑👑👑

❤ 6 · 🔁 0 · 💬 5 · цитат 1 · просмотров 3022  
https://x.com/toly/status/2134296475517804682

## 2026-12-19 14:55 UTC · цитата

Rumor has it that quantum transactions can only go up https://t.co/MZlpcA1aqc

❤ 210 · 🔁 18 · 💬 56 · цитат 10 · просмотров 32450  
https://x.com/toly/status/2134301684398690360

## 2026-12-19 15:20 UTC · пост

Antt is pretty cool but so far hasn’t been able to deslopify proofs any better than lean.  There might be an opportunity to basically write your own language in antt, but I think if it works you can basically rewrite the same thing in lean.  🦀🦀🦀

❤ 196 · 🔁 21 · 💬 47 · цитат 5 · просмотров 49856  
https://x.com/toly/status/2134307968816738306

## 2026-12-19 15:22 UTC · цитата

Look at what they’ve done to my little embedded system https://t.co/6TkTn7vIzt

❤ 117 · 🔁 8 · 💬 34 · цитат 0 · просмотров 36499  
https://x.com/toly/status/2134308401979310417

## 2026-12-19 15:23 UTC · ответ

@LuvMyScotchNeat Your business is gonna be S. O. L. While the bank investigates and you wont be able to make payroll.

❤ 1 · 🔁 0 · 💬 2 · цитат 0 · просмотров 2089  
https://x.com/toly/status/2134308674789409046

## 2026-12-19 17:37 UTC · ответ

@nykdotdev Yea.  Jacob will need to yell at them.  I think we should only do it for vector addresses though. So machines can use the dumb addresses for perf.

❤ 2 · 🔁 0 · 💬 2 · цитат 0 · просмотров 2028  
https://x.com/toly/status/2134342394648912181

## 2026-12-19 18:32 UTC · репост

RT @nykdotdev: Compared post-quantum Solana today (Devnet 4.5.0 TxV1 + Blueshift SBPF ML-DSA-44) vs native TxV2 tomorrow (Edgenet 5.0.0-alp…

❤ 0 · 🔁 7 · 💬 0 · цитат 0 · просмотров 11967  
https://x.com/toly/status/2134356274116702643

## 2026-12-19 18:33 UTC · репост

RT @nykdotdev: Every wallet, explorer, and indexer reading tx.transaction.signatures[0] as the transaction ID breaks on Solana TxV2.

Testi…

❤ 0 · 🔁 6 · 💬 0 · цитат 0 · просмотров 11996  
https://x.com/toly/status/2134356342131601465

## 2026-12-19 18:34 UTC · репост

RT @nykdotdev: Spent Saturday stress-testing TxV2 and ML-DSA-44 on live edgenet, then turned the findings into an open-source migration CLI…

❤ 0 · 🔁 7 · 💬 0 · цитат 0 · просмотров 11565  
https://x.com/toly/status/2134356637020463527

## 2026-12-19 18:34 UTC · репост

RT @callum_codes: Try v2 and 8kb transactions today!

`pnpm add @solana/kit@experimental`

Point it at https://t.co/0MxdmNmvOO

Check this…

❤ 0 · 🔁 14 · 💬 0 · цитат 0 · просмотров 12139  
https://x.com/toly/status/2134356700400632004

## 2026-12-19 18:35 UTC · цитата

We are proving everything with every prover https://t.co/4i6whM6t22 https://t.co/FrTKEfTjef

❤ 131 · 🔁 23 · 💬 2 · цитат 9 · просмотров 26316  
https://x.com/toly/status/2134356907267907811

## 2026-12-19 18:35 UTC · цитата

💯💯💯 https://t.co/7LLnviyeGM

❤ 121 · 🔁 5 · 💬 1 · цитат 1 · просмотров 38051  
https://x.com/toly/status/2134356993678946566

## 2026-12-19 18:35 UTC · цитата

💯💯💯 https://t.co/pICYkSVeXj

❤ 119 · 🔁 6 · 💬 2 · цитат 2 · просмотров 32797  
https://x.com/toly/status/2134357051606475049

## 2026-12-19 18:47 UTC · репост

RT @Leo_Elory: I asked Astra 6.3 to build me a downhill snowboarding game

12 hours of work

No game engine just code

Runs in the browser…

❤ 0 · 🔁 304 · 💬 0 · цитат 0 · просмотров 13251  
https://x.com/toly/status/2134360111196110862

## 2026-12-20 00:23 UTC · репост

RT @nykdotdev: Ran wave 13 of the post-quantum tests on Solana edgenet (5.0.0-alpha.2). 48/48 txs confirmed

1 ML-DSA-44 signer fits 62 uni…

❤ 0 · 🔁 5 · 💬 0 · цитат 0 · просмотров 9943  
https://x.com/toly/status/2134444659762250014

## 2026-12-20 00:24 UTC · цитата

👑👑👑 https://t.co/rysiCKJbUf

❤ 51 · 🔁 6 · 💬 1 · цитат 0 · просмотров 26499  
https://x.com/toly/status/2134444865492865402

## 2026-12-20 02:15 UTC · ответ

Rattle is amazing! Keep shipping!  It would be awesome to see antt lifted into native rust once you guys nail everything down.

I’ve been on quest to figure out how to get the models to generate a smart contract I could trust.  It’s been pretty hard to even specify what that means to Claude to the point that it could answer it, assuming it makes no mistakes.  

What i’ve gotten to is telling Claude to control my wallet, and only sign transactions and put funds at risk where it can formally verify that there is no smart contract risk.  Telling the agent, hey build this thing make no mistakes, just doesn’t quite work yet.  So the wallet agent files a bunch of issues, and the dev agent fixes them.

So this adversarial QA process nets out to something that i cant find any bugs in, but i can’t trust the output because its 500k lines of lean proofs that are very very dumb.  Implementation is ~10k, so it’s actually pretty amazing what it can accomplish.

I am trying to now get it to minimize the audit surface of the implementation + proofs.  So small set of declarations that tell the wallet it’s safe + impl, and the pile of machine check proofs that a human never has to look at.

❤ 13 · 🔁 0 · 💬 4 · цитат 2 · просмотров 2043  
https://x.com/toly/status/2134472816607346807

## 2026-12-20 02:19 UTC · репост

RT @dreamsin_3d: top temporal scientists have created the fastest svm ever designed by a factor of 3 

more cus per block
more cus per tran…

❤ 0 · 🔁 6 · 💬 0 · цитат 0 · просмотров 9200  
https://x.com/toly/status/2134473709239107821

## 2026-12-20 02:21 UTC · репост

RT @josephdelong: https://t.co/acEUep7y93

❤ 0 · 🔁 1 · 💬 0 · цитат 0 · просмотров 9085  
https://x.com/toly/status/2134474183237304763

## 2026-12-20 02:25 UTC · репост

RT @Kvothe_Web3: I’m taking my time with rattlesnake because there’s a question I want to answer before shipping a product.

Can we use Rat…

❤ 0 · 🔁 5 · 💬 0 · цитат 0 · просмотров 9102  
https://x.com/toly/status/2134475311383457851

## 2026-12-20 02:26 UTC · цитата

Build more data centers https://t.co/IEr9Yk8nzD

❤ 338 · 🔁 19 · 💬 57 · цитат 8 · просмотров 33224  
https://x.com/toly/status/2134475554342715795

## 2026-12-20 02:27 UTC · репост

RT @MidTermDev: More so bullish on the product than the programming language. duh.

❤ 0 · 🔁 11 · 💬 0 · цитат 0 · просмотров 8930  
https://x.com/toly/status/2134475836967518297

## 2026-12-20 02:30 UTC · репост

RT @lux8net: Tested Solana v2 txs on edgenet with @solana/kit experimental: a post-quantum ML-DSA-44 + Ed25519 signed tx (4 KB) confirmed i…

❤ 0 · 🔁 1 · 💬 0 · цитат 0 · просмотров 8475  
https://x.com/toly/status/2134476570714902664

## 2026-12-20 02:31 UTC · репост

RT @nykdotdev: Ran a bounded live burst and wire-ceiling test on Solana Edgenet (5.0.0-alpha.2). Two numbers stood out for post-quantum TxV…

❤ 0 · 🔁 5 · 💬 0 · цитат 0 · просмотров 9109  
https://x.com/toly/status/2134476667431301238

## 2026-12-20 02:32 UTC · ответ

@udiWertheimer Because they want to have the state mandate this for everyone, including oss

❤ 8 · 🔁 0 · 💬 2 · цитат 0 · просмотров 1954  
https://x.com/toly/status/2134476887506452892

## 2026-12-20 02:36 UTC · цитата

🤯🤯🤯 https://t.co/ssOw4njc08

❤ 111 · 🔁 20 · 💬 1 · цитат 4 · просмотров 26393  
https://x.com/toly/status/2134478013551329327

## 2026-12-20 02:47 UTC · репост

RT @nykdotdev: Built and deployed a FIPS 204 ML-DSA-44 verifier inside an SBPF v3 smart contract live on Solana Edgenet (5.0.0-alpha.2) to…

❤ 0 · 🔁 6 · 💬 0 · цитат 0 · просмотров 8501  
https://x.com/toly/status/2134480819255451648

## 2026-12-20 02:48 UTC · репост

RT @subhdotsol: moved 10 sol on @solana devnet using a post quantum signature.

the vault has no private key. instead, our program verifies…

❤ 0 · 🔁 5 · 💬 0 · цитат 0 · просмотров 8992  
https://x.com/toly/status/2134481019613118849

## 2026-12-20 02:52 UTC · цитата

🚂🚂🚂 https://t.co/a1v5j64viO

❤ 45 · 🔁 9 · 💬 1 · цитат 1 · просмотров 17232  
https://x.com/toly/status/2134482091735908356

## 2026-12-20 02:53 UTC · репост

RT @0xSrMessi: Been testing TxV2 on Solana's post quantum Edgenet today.

Got two independent ML-DSA-44 signers into a single transaction.…

❤ 0 · 🔁 2 · 💬 0 · цитат 0 · просмотров 7904  
https://x.com/toly/status/2134482202453016654

## 2026-12-20 02:53 UTC · репост

RT @abhineet_baghel: rewrote my old rust solana arb bot in pinocchio and rattle - 

router cost for a 2-leg arb:
Rust - 9,686 CU
Rattle - 6…

❤ 0 · 🔁 4 · 💬 0 · цитат 0 · просмотров 8804  
https://x.com/toly/status/2134482292097909178

## 2026-12-20 02:58 UTC · цитата

A 3 year old with a handful of sand could rek this thing in 15 seconds https://t.co/jGRgtsalBr

❤ 134 · 🔁 3 · 💬 3 · цитат 0 · просмотров 37001  
https://x.com/toly/status/2134483469875269723

## 2026-12-20 03:26 UTC · цитата

🚂🚂🚂 https://t.co/1NvKGfH2j7

❤ 84 · 🔁 7 · 💬 1 · цитат 3 · просмотров 8710  
https://x.com/toly/status/2134490486618702066

## 2026-12-20 03:44 UTC · ответ

@andrewfenton @mattyryze It’s really a crazy coincidence that his kids happen to be the most qualified altruists on the planet. https://t.co/XUE1AtlYEt

❤ 4 · 🔁 0 · 💬 3 · цитат 0 · просмотров 1394  
https://x.com/toly/status/2134495049459396729

## 2026-12-20 04:24 UTC · репост

RT @nykdotdev: On live Edgenet PQ (`apfitzge/agave` 5.0.0-alpha.2), it takes 0.041 SOL to starve 86.9% of a Solana block's compute.

4,138…

❤ 0 · 🔁 1 · 💬 0 · цитат 0 · просмотров 8772  
https://x.com/toly/status/2134505293363188109

## 2026-12-20 04:27 UTC · ответ

@andrewfenton @mattyryze He didn’t hire them to earn it, because they would obviously be bad at it.  He hired them to give it away, because any idiot will do.  

The wealth isn’t the dollars or the shares.  It’s the actual goods and services produced by labor at a profit.  That’s the hard part.

❤ 5 · 🔁 0 · 💬 1 · цитат 1 · просмотров 3545  
https://x.com/toly/status/2134505857652244599

## 2026-12-20 04:27 UTC · цитата

@mattyryze @andrewfenton https://t.co/kVCPBLy0Z2 https://t.co/5KlW49YIbD

❤ 1 · 🔁 0 · 💬 0 · цитат 0 · просмотров 1164  
https://x.com/toly/status/2134505956411363675

## 2026-12-20 04:35 UTC · цитата

Recursively maximize shareholder value https://t.co/fyuNAJ41X6

❤ 66 · 🔁 3 · 💬 15 · цитат 0 · просмотров 16100  
https://x.com/toly/status/2134508006012539117

## 2026-12-20 04:36 UTC · ответ

@santiagoroel He didn’t hire his kids to earn it because they would obviously be bad at it, he hired them to give it away because any idiot can give money away.

❤ 14 · 🔁 1 · 💬 6 · цитат 1 · просмотров 2142  
https://x.com/toly/status/2134508181250531458

## 2026-12-20 04:43 UTC · ответ

lol.  It’s incredible that the most effective charity people just happened to be his kids.  What an incredible coincidence.  Like the odds of LeBron and Bronny playing on the lakers.  

He didn’t hire them to earn it because they would be bad at it, he hired them to give it away because any idiot can give money away.

❤ 3 · 🔁 0 · 💬 2 · цитат 0 · просмотров 1230  
https://x.com/toly/status/2134509904480346574

## 2026-12-20 04:52 UTC · ответ

@sujayakar314 @bertcmiller Claude is pretty good at getting the intent of what I want from a users perspective, if we kind of go through the Socratic method/20 questions.  Especially if a similar product already exists, you can get it to make the implementation pretty close to right.

❤ 3 · 🔁 0 · 💬 0 · цитат 0 · просмотров 1132  
https://x.com/toly/status/2134512169341600188

## 2026-12-20 05:03 UTC · ответ

@andrewfenton @mattyryze I am not that cynical in real life.  Entrepreneurship is what gives us any chance to make the world richer, and 19/20 fail at it.  So even if his kids totally spend it on the wrong things it’s mostly a wash and not a big deal.

❤ 6 · 🔁 0 · 💬 3 · цитат 0 · просмотров 3339  
https://x.com/toly/status/2134514915855810859
