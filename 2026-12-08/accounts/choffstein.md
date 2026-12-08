# @choffstein — посты за 2026-12-08

Всего: 20

## 2026-12-07 15:05 UTC · пост

1/ Got into a debate recently: if you're replicating a hedge fund index, how important is it to do it net or gross of underlying manager fees?

Intuition on the impact in the thread below. https://t.co/PcQb5ncUXH

❤ 49 · 🔁 1 · 💬 5 · цитат 2 · просмотров 10272  
https://x.com/choffstein/status/2129955450003067344

## 2026-12-07 15:05 UTC · ответ

2/ Regression-based replication takes an index's daily returns and regresses them on underlying factors (e.g. futures markets).

The beta on each factor is your position in it.

But if fees are baked into the index's return, does that somehow leak into position sizing? https://t.co/R3X8mGz0LD

❤ 4 · 🔁 0 · 💬 2 · цитат 0 · просмотров 1002  
https://x.com/choffstein/status/2129955453560078457

## 2026-12-07 15:05 UTC · ответ

4/ Performance fees, however, are a totally different animal.

These fees accrue whenever a fund is above it's previously crystalized high-water mark (highest NAV at the end of its prior fee period, often quarterly).  

When above this level, a 20% fee means net returns move 80% https://t.co/rwiIugm55G

❤ 3 · 🔁 0 · 💬 1 · цитат 0 · просмотров 565  
https://x.com/choffstein/status/2129955459511591319

## 2026-12-07 15:05 UTC · ответ

3/ To build some intuition, let's start with a fund that only ever holds 100% long gold.

Trivial for the regression-based approach to back out.

What happens if we slap on a large management fee?

The returns will still be driven entirely by a 100% position in gold.  No amount https://t.co/gV3H7JG4OV

❤ 3 · 🔁 0 · 💬 1 · цитат 0 · просмотров 822  
https://x.com/choffstein/status/2129955456718123367

## 2026-12-07 15:05 UTC · ответ

5/ Now consider the same 100% gold fund and slap on a 100% performance fee.

Above the mark, net NAV can't move.  The returns will look like 0% gold.

Below the mark, returns look like 100% gold. https://t.co/aUgzkG3IOO

❤ 1 · 🔁 0 · 💬 1 · цитат 0 · просмотров 533  
https://x.com/choffstein/status/2129955462078493126

## 2026-12-07 15:05 UTC · ответ

7/ But now consider a fund that seeks to provide gold exposure with a constant 10% volatility.

The performance fee will still shrink the regressed weights when they're in play.  

But if you know it's targeting 10% volatility, you really just need the regression for direction https://t.co/uc9Od522ow

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 474  
https://x.com/choffstein/status/2129955467535298950

## 2026-12-07 15:05 UTC · ответ

6/ Clearly you'd want to be modeling gross returns rather than net returns here to capture the underlying return driver.

If you don't, the position you get back will shrink when the performance fee is in play.

So, performance fees scale position sizes.  

And that's the problem https://t.co/EoYlwUJoaX

❤ 3 · 🔁 0 · 💬 1 · цитат 0 · просмотров 510  
https://x.com/choffstein/status/2129955464699854874

## 2026-12-07 15:05 UTC · ответ

8/ For CTAs, most funds look like the latter.  

They tend to size by volatility and target a known level of risk.

So, if you regress and then vol target after, fitting to net is "fine." https://t.co/qi6vnISLlP

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 436  
https://x.com/choffstein/status/2129955470307672113

## 2026-12-07 15:05 UTC · ответ

10/ The implications are clear at extremes.  Assume a 100% performance fee on the underlying managers.

Let's say Gold is above its mark but WTI isn't.  The net index will move entirely with WTI and the regression will say "100% oil"  The vol target scales oil up to full risk. https://t.co/zGYEPdaiRI

❤ 1 · 🔁 0 · 💬 1 · цитат 0 · просмотров 409  
https://x.com/choffstein/status/2129955476271955979

## 2026-12-07 15:05 UTC · ответ

9/ There are, of course, important wrinkles to consider.

These indexes are made up of multiple managers.  How does this logic change depending on how homogenous they are?

Consider two cases.  In the first, an index is made up of two 10% volatility targeting funds: Brent and https://t.co/qpa2ZGEusF

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 431  
https://x.com/choffstein/status/2129955473293975665

## 2026-12-07 15:05 UTC · ответ

11/ In the same setup with Brent and WTI, not only is it far less likely for them to be hitting high water marks at different times, but even if they are, they're so correlated it doesn't really matter. https://t.co/QBexEvbjZ2

❤ 1 · 🔁 0 · 💬 1 · цитат 0 · просмотров 377  
https://x.com/choffstein/status/2129955478935396715

## 2026-12-07 15:05 UTC · ответ

12/ In a simulation with a 20% fee, applying a post-fit volatility target removed 91% of the fees tracking error for a Brent/WTI mix, but only 42% for gold and WTI.

The volatility target can fix a resize but not a tilt. https://t.co/dTgvzyaC1r

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 365  
https://x.com/choffstein/status/2129955481510666296

## 2026-12-07 15:05 UTC · ответ

14/ But why not just gross the index back up instead?  Even if you get every manager's fee rate and crystallization schedule, you'd also need their individual returns.  Which, often, simply aren't published.

So, you can try to approximate it at the index level, but we return back to the homogenous vs heterogenous composition issue.

❤ 1 · 🔁 0 · 💬 1 · цитат 0 · просмотров 318  
https://x.com/choffstein/status/2129955488603267533

## 2026-12-07 15:05 UTC · ответ

13/ This means that if we're blending managers that are reasonably correlated and all applying volatility targeting approaches, we can scale our weights after we fit net index returns to get back to a gross approximation.

❤ 1 · 🔁 0 · 💬 1 · цитат 0 · просмотров 327  
https://x.com/choffstein/status/2129955485646291312

## 2026-12-07 15:05 UTC · ответ

15/ One last catch: volatility targeting assumes you know the target.  

For one fund, that's possible.  

For an index, you're estimating it and it's technically a moving target given position divergences among underlying managers. https://t.co/uQ3o7EJwgg

❤ 2 · 🔁 0 · 💬 1 · цитат 0 · просмотров 1626  
https://x.com/choffstein/status/2129955490574524421

## 2026-12-07 15:05 UTC · ответ

16/ TL;DR: Management fees don't impact your regressed positions.  

In a single strategy, performance fees shrink positions.  If it's a volatility-targeting strategy, you can re-scale weights to target gross.

In a multi-manager index, composition matters.  No matter what you do to reconstruct gross, there is noise.  But in certain scenarios – which I think an index of trend managers falls under – you can use volatility targeting re-scaling as a proxy.

❤ 8 · 🔁 0 · 💬 2 · цитат 0 · просмотров 1582  
https://x.com/choffstein/status/2129955494517264890

## 2026-12-07 17:11 UTC · пост

New stacked fund about to hit the market...

$WNTE from Winton.

100% US Equity + 100% Managed Futures (mostly trend + some carry).

Read more: https://t.co/ieagcZkWPt

Expecting it to be listed on the Nasdaq soon.

🥞🚀

❤ 57 · 🔁 4 · 💬 6 · цитат 0 · просмотров 7816  
https://x.com/choffstein/status/2129987216860672232

## 2026-12-07 18:01 UTC · цитата

This Thursday 👇 https://t.co/hWft9rUjgG

❤ 7 · 🔁 1 · 💬 0 · цитат 0 · просмотров 3147  
https://x.com/choffstein/status/2129999716746445221

## 2026-12-07 18:41 UTC · пост

👋 Hey LPL Advisors

After 2+ years of conversations, your home office has built out its governance controls enough to consider Return Stacked® ETFs.

The bad news is that with internal personnel turnover, previously filed onboarding requests were lost.

So, if you're interested

❤ 42 · 🔁 3 · 💬 5 · цитат 0 · просмотров 10249  
https://x.com/choffstein/status/2130009744593105403

## 2026-12-07 19:35 UTC · ответ

@Keifreibierrr Well, they're not even available yet... so, not yet.

❤ 2 · 🔁 0 · 💬 0 · цитат 0 · просмотров 334  
https://x.com/choffstein/status/2130023520021467553
