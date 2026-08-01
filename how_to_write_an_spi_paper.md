# A guide to writing an (at least moderately) interesting paper about safe (Pareto) improvements

[Caspar Oesterheld](mailto:caspar.oesterheld@googlemail.com) (Winter 2025/26)

Of all my research works, the *safe improvements* direction is by far the easiest to build on. I here provide one specific general “recipe” for a paper (or other research project) on safe improvements. (There are lots of very different types of work one can do based on the SI concept.) In particular, I hope this guide will be accessible to very early career researchers, who haven’t written a paper before.

### Required background

* You need some generic background on “university mathematics”, such as writing mathematical proofs.  
  * You’ll eventually need to write things up in LaTeX, but this is something you can pick up while you’re working on it.  
* You’ll also need to have (or attain) a good sense of what (CS/math/game theory) papers look like in general.  
  * (You don’t need to have *written* a scientific paper before, though\!)  
  * Having read a few similar-style papers is useful.  
  * Some general resources on writing a paper  
    * [Simon Peyton Jones: *How to write a great research paper* (talk)](https://simon.peytonjones.org/great-research-paper/)  
    * Justin Zobel: *Writing for Computer Science* (book)

For the more technical specifics, the required background knowledge depends a lot on what exactly you end up doing. But the main candidates are:

* Game theory (or perhaps just general discrete math)  
  * There isn’t much concrete required “knowledge” here. (Of course, if you work with, say, extensive-form games, you should, of course, know what an extensive-form game is, and so on. But you don’t need to, say, know a lot of facts about Nash equilibria.)  
  * Here are some concepts that you should know, though, if you want to understand this guide: Normal-form games, game isomorphisms, (iterated) elimination of dominated strategies, the concept of Nash equilibrium, and the fact that a game may have multiple equilibria, classic games (Prisoner’s Dilemma, Stag Hunt, Game of Chicken).  
  * I think it is helpful to have some intuition about what kinds of things can happen in games. For instance, (depending on the details of what you end up working on) it’s important (or at least helpful) to relatively quickly understand that removing one of Player 1’s actions might *help* Player 1\.  
* Algorithms and computational complexity  
  * You should know the basics and have some experience. Something like an introductory algorithms and complexity courses in undergrad CS degrees will suffice.  
    * Probably you should know what the complexity class NP is.  
    * You should have some experience with designing and analyzing algorithms. For example, you should be able to tell (usually quickly) whether an algorithm runs in polynomial time.  
    * You should have some experience with constructing reductions to prove (say) NP-hardness results.  
  * Sometimes problems will be solvable by [linear programming](https://en.wikipedia.org/wiki/Linear_programming). If you face such problems, you’ll need to have some experience with linear programming (or be able to pick it up quickly). Fortunately, linear programming is not very complicated – it’s just optimizing a linear objective subject to linear (equality and inequality) constraints.  
  * An example of a book you could use is Dasgupta, Papadimitrious, Vazirani: *Algorithms*. In general, most introductory (undergrad-level) textbooks or courses on topics like “algorithm and complexity” will do. The topic you’re most likely to miss out on in such books/courses is probably linear programming. (For instance, none of the courses in my CS undergraduate degree covered linear programming.)

### Learning about SIs

First things to read:

* For a (hopefully) relatively accessible introduction and overview, you can check out my [blog post for the CMU CSD blog](https://www.cs.cmu.edu/~csd-phd-blog/2025/safe-pareto-improvements/).  
* Sections 1–4 of Sauerberg and Oesterheld: "[Promises Made, Promises Kept: Safe Pareto Improvements via Ex Post Verifiable Commitments](https://arxiv.org/abs/2505.00783)". (AAAI 2026\)  
  * Section 3 in particular is a good example of a relatively minimal example of the set of results that the present guide is aiming for.  
* Perhaps also Sections 1–4 of Caspar Oesterheld, Vincent Conitzer: "[Choosing What Game to Play without Selecting Equilibria: Inferring Safe (Pareto) Improvements in Binary Constraint Structures](https://cgi.cse.unsw.edu.au/~eptcs/paper.cgi?TARK2025:36)". (TARK 2025\) It’s less clear how important it is to read this. This paper provides some abstract conceptual foundations that are perhaps resolving confusions for some readers (as they did for the primary author of the paper) but inducing confusion in others.

My original SPI paper [(Oesterheld and Conitzer 2022\)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf) is essentially also the kind of paper that this guide may produce, but the high-level concepts weren’t nearly as clear in my mind, yet, so I think it’s a less helpful read than the above.

You definitely don’t have to read all of this to understand this guide. But I will assume that you know what a safe (Pareto) improvement is and that you know most of the basic terms (e.g., “outcome correspondence assumption”).

### Constructing the project step by step

At a high-level, here’s the setting that we will consider (which you should have seen in prior SPI work). By default, a game G will be played. A principal, whose perspective we generally take, can intervene in some way to modify or replace G (e.g., slightly perturbing some payoff). The principal has some objective (e.g., maximizing social welfare) and wants to intervene in a way that improves on G. To judge whether an intervention is good, we use the SI framework: we use assumptions about how pairs of games relate (e.g., the assumption that isomorphic games are played isomorphically). That is, we will ask, given a default game G, is there some way to intervene on G to obtain a game G’ such that our assumptions imply that G’ is better for us (the principal) than G.

Below we choose the different aspects of this setup step by step. Of course, in reality these different aspects are connected in various ways. So you shouldn’t expect to choose them independently. Some connections between the different steps are discussed below. Plausibly you’ll go through the steps multiple times.

#### Step 1: Choose a game model/class

First you have to choose what games you’re going to find SIs in.

The simplest ideas are to use relatively generic classes of games: 

* Normal-form games  
  * As of late 2025, all my existing published papers on SIs use normal-form games.  
* [Bayesian games](https://en.wikipedia.org/wiki/Bayesian_game), which model private information  
* Game models that explicitly model both private information and the multi-step nature of many strategic interactions  
  * Extensive-form games  
  * Partially observable stochastic games (basically a multi-player version of [POMPDs](https://en.wikipedia.org/wiki/Partially_observable_Markov_decision_process))  
  * Multi-agent influence diagrams ([Koller and Milch 2003](https://www.sciencedirect.com/science/article/abs/pii/S0899825602005444))

Less straightforward choices (from an SI perspective):

* Continuous games  
  * If you want to give algorithms / complexity results, you’ll need to think about how to (finitely) represent these. E.g., you could specifically consider finite-degree polynomials.  
* Various “specific” (non-generic) classes of games, often aimed at representing specific real-world applications or phenomena, such as [congestion games](https://en.wikipedia.org/wiki/Congestion_game), [repeated games](https://en.wikipedia.org/wiki/Repeated_game)  
* Voting rules (which induce a game played between the voters)  
* Mechanism design settings (since mechanisms induce a game played between the participants)  
* Various game representations aimed at being more efficient than the standard ones, e.g., circuit games (normal-form games where utilities are represented by a boolean circuit), “sparse games” (normal-form games where we only represent the utilities that aren’t equal to zero), polymatrix games.   
  * Generally I typically view a lot of these representations mostly as suitable for “bonus” / follow-up results rather than as a starting point. For instance, I’d find it odd to prove a result about polymatrix games without saying anything about the analogous question for normal-form games. Some examples of how succinct game representations can be natural follow-up results:  
    * One problem with normal-form games is that the size of the game increases exponentially with the number of players. This can make it awkward to analyze computational complexity as the number of players increases. In particular, an algorithm that runs in exponential time as a function of the number of players (e.g., because it iterates over all subsets of players) may be running in polynomial time as a function of the size of the input (the size of the normal-form game). To capture the hardness induced by increasing the number of players, one typically needs to consider a way to represent games that doesn’t necessarily grow exponentially in the number of players, such as representing a game by a list of only those entries in the payoff matrix that are nonzero.

My high-level recommendation is to just go with normal-form games to start with. The main reasons to consider something else is if you have somewhat specific interests, e.g., you want to model interventions that can’t be modeled in normal-form games (say, interventions on what information is available), you’re specifically interested in extending various aspects of the SI formalism (like the assumption that normal-form games are played isomorphically) to other kinds of games (say, extensive-form games).

Some more detailed considerations regarding what you should pick:

* If you pick normal-form games (or something relatively close to normal-form games), you can borrow more (and more easily) from the existing SI work. For instance, you can take the outcome correspondence assumptions of the prior papers as a starting point without need for (major) adaptation. If you move quite far from normal-form games, say, to extensive-form games, then you’ll need to adapt lots of aspects from prior work. For instance, you’d need to pick a notion of isomorphism between EFGs (e.g., see [Thompson 1952](https://www.rand.org/content/dam/rand/pubs/research_memoranda/2009/RM759.pdf); [Elmes and Reny 1994](https://www.sciencedirect.com/science/article/pii/S0022053184710015); Casajus [2003](https://www.sciencedirect.com/science/article/abs/pii/S0165489603000647), [2006](https://www.sciencedirect.com/science/article/abs/pii/S0165489605000958)), you need to figure out the complexity of deciding whether two EFGs are isomorphic, etc. Consequently:  
  * The fastest way to a “mini paper” (a text that has all the components of a typical paper (e.g., results) but not enough content for a paper at a major conference) on SIs is definitely to consider normal-form games.  
  * If you pick a new game model – say – extensive-form games, you automatically take on a bunch of tasks whose completions are, I’d argue, valuable contributions to the SI literature and the more general game theory literature. (E.g., you might characterize the computational complexity of deciding EFG isomorphism.) This can be viewed as an argument in favor of considering a new game structure. That said:  
    * If you pick normal-form games, I don’t think it’ll be difficult to come up with enough things to do. So you shouldn’t pick EFGs on the worry that otherwise you won’t have enough for a paper.  
    * My guess would be that many readers won’t appreciate the difficulties of extending various ideas from normal-form to extensive-form games.  
  * Picking something like voting as a setting could allow for extraordinarily interesting and surprising contributions. But it also will make your job much harder. Unless you feel like you know what you’re doing, my guess is that you’re more likely to not get anywhere with this.  
* In Step 2, you’ll pick a mode of intervening on games. When choosing a game class you have to plan ahead a little. For one, your game class has to allow your intervention mode. For instance, if you’d like to model interventions on the information structure, you have to use a game model that expresses the information structure (e.g., extensive-form games). Somewhat less obviously, if you study an intervention that doesn’t depend on, say, private information, it’s a bit less natural to pick (exclusively) game models that model private information. So, for instance, if your intervention class is paying the players for taking specific actions, it would be a little odd to only consider this in extensive-form games rather than normal-form games (see the “Coherent and focus” section below).  
* You have to pick some class of games that have the potential for multiple substantially different equilibria. For instance, zero-sum games are not a natural fit.

#### Step 2: Pick a mode of intervention

Next you can pick a “mode of intervention”. In general, this can be anything that specifies for a given game a set of new games.

Some (relatively obvious) ideas that I’m sure one can obtain interesting results for:

* Reward sharing (e.g., make it so that 30% of Player 1’s reward goes to Player 2\)  
  * E.g., see [Willis & Luck (2023): “Resolving social dilemmas through reward transfer commitments”](https://kclpure.kcl.ac.uk/ws/portalfiles/portal/207013371/ALA2023_paper_65.pdf) for a discussion of this intervention without discussing SIs  
* Conditional reward transfers (e.g., make it so that if the outcome of the game is X, then a utility/reward of y is transferred from Player i to Player j)  
  * See [Sauerberg & Oesterheld (2024): “Computing Optimal Commitments to Strategies and Outcome-Conditional Utility Transfers”](https://arxiv.org/abs/2402.06626) and references therein for a discussion of this intervention without discussing SIs.  
  * You could also consider transfers from the principal (the entity intervening on the game) to the players or from the players to the principal  
  * Perhaps a slightly related mode of intervention (because the effect is presumably similar): making particular actions more salient / [focal](https://en.wikipedia.org/wiki/Focal_point_\(game_theory\)) (thus making them more likely to be played, similar to a small payment)  
* Conditional reward “burning” (e.g., make it so that if the outcome of the game is X, then Player i’s reward is decreased by y)  
* Disarmament  
  * This is the intervention studied in Section 3 of [Sauerberg and Oesterheld (2026): “Promises Made, Promises Kept: Safe Pareto Improvements via Ex Post Verifiable Commitments”](https://arxiv.org/abs/2505.00783)  
  * One could in particular consider mixed disarmament (e.g., committing to take a particular action with at most 90% probability) (cf. [Deng and Conitzer 2017](https://www.cs.cmu.edu/~conitzer/disarmamentAAAI17.pdf), the paper that introduced the term “disarmament”). This is not considered in the above paper.  
* Modifying the information structure, e.g. in extensive-form games you could consider merging or splitting information sets.  
  * For an examples of non-SI work on such an interventions, see:  
    * [Bayesian persuasion](https://en.wikipedia.org/wiki/Bayesian_persuasion)  
    * [Berker et al. (2025)](https://ojs.aaai.org/index.php/AAAI/article/view/33489) (splitting information sets)  
* Adding commitment mechanisms, e.g.:  
  * adding a mediator as per [Monderer and Tennenholtz (2009)](https://www.sciencedirect.com/science/article/pii/S0004370208001422)  
  * adding “conditional strategies” (e.g., in a normal-form adding a strategy for Player 1 that is resolved to action a if Player 2 plays one type of action and is resolved to action b if Player 2 plays a different type of action)

Some ideas that I think are much harder to get interesting results for:

* Adding repetition, i.e., turning a one-shot game into some sort of [repeated game](https://en.wikipedia.org/wiki/Repeated_game)  
* Changing the order in which players choose (cf. [Arieli et al. 2017](https://www.sciencedirect.com/science/article/pii/S0899825617301434?via%3Dihub))   
* Relatedly, giving one player the ability to simulate the other players (as studied by [Kovarik et al. 2023](https://arxiv.org/abs/2305.11261))

In general, what interventions you can pick depends, of course, on what type of base game you consider and the more specific of a game model you choose, the less you can apply the above generic ideas. E.g., the above generic ideas for interventions mostly don’t apply if you consider voting as a setting. (In a voting context, interventions would be modifications of the voting rule.) If you want to study interventions on what information is available to the players, you need a game model that models players receiving information (e.g., extensive-form games rather than normal-form games). Conversely (and as mentioned above) your choice of game model in Step 1 may put you under some pressure to use the new features of that game model. (See the “Coherence” section below.)

Alternatively, you can also consider the question of comparing just pairs of games, without considering how these are obtained from each other. For instance, you could just ask the question: When is one extensive-form game an SI on another?

You can have varying levels of ambitiousness w.r.t. your choice of intervention. The only necessary condition is that (non-trivial) SIs should sometimes exist under this intervention. (Perhaps an interesting paper should be written showing that a given intervention that we’d expect to yield SIs actually doesn’t ever yield any SIs. But this would be quite a different paper. In some cases, it may also be interesting that a particular game admits no SI. For instance, it’d be interesting to show that some voting rule cannot be “SI-ed” on. Again, this would be quite a different paper than what is described in this guide.) There are probably also other settings that are similarly “trivial”/uninteresting because SIs *always* exist – you should avoid those settings, too.

If you want to be ambitious, here are some considerations for what makes an especially good model of intervention:

* If you’re serious about writing a conference paper, then it’s useful to already think about how you might vary the intervention to obtain multiple results. E.g., if you consider choosing payments as an intervention type you can already think about considering different budget constraints, different ways in which the payments might be costly to the principal, and so on.  
* I think it’s interesting to try to come up with interventions that are somewhat tailored to the SI framework, i.e., that one wouldn’t think about much without the SI framework. The token games of Section 4 of [Sauerberg et al. (2026)](https://arxiv.org/pdf/2505.00783) are a great example of this. The original [utility function SPI paper](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf) is also such an example.  
* Similarly, it’s good to come up with interventions that you expect to yield SIs especially often. For instance, perhaps you hope that reward sharing is especially good at producing SPIs or social-welfare SIs.  
* It’s also good to think about applicability. How widely available is this type of intervention?

#### Step 3: Pick some outcome correspondence assumptions

The “default” is to go with the following two:

* Elimination of dominated actions  
* Isomorphic games are played isomorphically

Note that if you pick a new game model (something other than normal-form games), then you’ll have to invent new versions of these assumptions. In some cases, this already requires non-trivial work and might allow for various alternative ideas.

Generally coming up with substantial new outcome correspondence assumptions is a good way to make the paper much more interesting and novel. That said, it’s also a way to make the paper be a bit too “all-over-the-place” if you introduce a lot of other novelties elsewhere and these novelties aren’t connected in some way. (See the “interesting-ness” section.)

With that said, if you’d like to add some further assumptions, please check out Chapter 5 of [my dissertation](https://www.andrew.cmu.edu/user/coesterh/oesterheld_dissertation.pdf) for various ideas.

Some considerations for picking assumptions:

* Most obviously, an assumption should be plausible.  
* It’s also good to pick an assumption that is simple and elegant.  
* From the perspective of the SI framework, it’s especially valuable to try to pick strong assumptions (assumptions that allow you to say things about lots of games) and in particular assumptions that are powerful for constructing SIs.  
* Assumptions that are specific to (or especially interesting for) your game model and intervention are good (again see the “interesting-ness” section below). For example:  
  * If you consider extensive-form games, a natural new assumption is that isomorphic *subgames* are played isomorphically.  
  * Let’s say you consider reward sharing, i.e., the intervention of forcing players to give, say, 10% of their reward to the other player. In many cases this will be beneficial (at least in terms of social welfare) by – intuitively – nudging players toward more socially desirable equilibria, without actually changing the set of equilibria. For instance, in a symmetric Stag Hunt, reward sharing retains the original pure equilibria of the game but makes it more attractive to play Stag. It’s natural to give a general version of this assumption. (See Oesterheld and Conitzer (2025, Assumption 4 in Section 5.1) for an assumption similar to this.)  
    * An additional, more in-the-weeds note: The SPIs of prior papers usually involve transferring the game to a different part of the payoff matrix. E.g., in the Demand Game of Oesterheld and Conitzer (2022), the intervention (changing the representatives utility functions) moves the game from the DM/RM to the DL/RL quadrant of the game. Much of the isomorphism assumption is about remapping the actions (action labels).

      In contrast, reward sharing as an intervention allows for SPIs that don’t move the strategic interaction to a different part of the payoff matrix. This is illustrated by the Stag Hunt example above. As a result, interesting work can be done using an assumption that assumes both games have the same action labels. This might make your job in formulating assumptions easier.

#### Step 4: Pick a preference model

Now pick the principal’s preferences (i.e., the preferences that guide the choice of an intervention of the game). In the abstract, the most natural types of preferences are the following:

* Pareto preferences, i.e., one outcome is better than another if it is better from the perspective of all players  
  * Both of my prior “applied” SI papers (i.e., [Oesterheld and Conitzer (2022)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf) and [Sauerberg and Oesterheld (2026)](https://arxiv.org/abs/2505.00783)) have picked this preference model  
  * Note that Pareto preferences are incomplete. There are pairs of outcomes such that neither is Pareto better than the other.  
* Preferences of one of the players, e.g., without loss of generality Player 1  
  * For example, under these preferences it’s good to transfer one unit of utility from Player 2 to Player 1 in every outcome, whereas this wouldn’t be a safe *Pareto* improvement.  
* Social welfare  
* Generic given preferences (i.e., any preferences over the outcomes of all the different games)  
  * You could consider both complete preferences over outcomes or incomplete preferences. 

But you could consider lots of other types of preferences as well. For instance:

* You could consider specifically the objective of making the game result in a specific outcome or a specific set of outcomes. (The latter can be viewed as having a binary utility function over outcomes: every outcome is either good – in the set of desired outcomes – or bad.) Similarly you could consider the objective of making a particular player play an action in a specific set.  
  * This is a bit like the objective considered by [Monderer and Tennenholtz (2004)](https://arxiv.org/abs/1107.0022).  
* You could also combine different preferences. E.g., you could adopt the goal of Pareto-improving the outcome while also improving the outcome as judged by your own (arbitrary given) preferences over outcomes.

Sometimes there are interactions with the game class, intervention model or even assumptions. For example:

* If you intervene in the game by paying the players in some way, you’ll have to specify the cost of these payments from your (the principal’s) perspective.  
* Some interventions are motivated by specific objectives. For instance, I think reward sharing as an intervention is interesting mostly from the perspective of wanting to maximize objectives like social welfare.  
* If you consider (as per the above) the (sole) objective of making a specific outcome be played, then, I’d assume, you have to choose somewhat specific assumptions and intervention models to get interesting results.

There’s a bit less that can go right or wrong here, but some combinations of preferences and interventions don’t allow for interesting results. For example, if your goal is to help Player 1, then a lot of interventions will be “too powerful” and will always allow you to get Player 1 what she wants.

Also:

* As someone who wants to promote social welfare (rather than rigging a game to favor my buddy Bob) I view finding safe *Pareto* improvements and safe *social welfare* improvements as more valuable.  
* I personally find safe *Pareto* improvements especially natural, for the following reason. In some sense, the SI framework is about constructing interventions that are good from a broad range of perspectives (namely, a broad range of views about how the multiplicity of strategic solutions will be resolved). In practice, we may imagine that one reason for SIs to be especially important is that to implement an intervention we need approval from a large number of stakeholders and these stakeholders might have different views about how equilibrium selection will be resolved. The Pareto constraint is a very similar “good from all perspectives”-type constraint.

#### Step 5: Prove results

##### 5.1 When do SPIs exist under the intervention

Probably the first thing you should do is come up with some examples, both to get an intuition and to make sure the setting is suitable. In particular:

* Come up with an example under which there exists an intervention that induces an SPI. (I.e., are there games s.t. there is an intervention that induces an SPI.)  
  * In particular, are there cases where “non-trivial” SPIs exist? (Forcing mutual cooperation in the Prisoner’s Dilemma is an SPI, but a “trivial” one, because it doesn’t require (non-trivial) assumptions about pairs of games.)  
  * If the answer to this question is “no”, then typically the setting won’t be suitable (as discussed above).  
* Try to come up with a case in which there is no SPI-inducing intervention? In other words, is there *always* an SPI?  
  * If there is always an SPI, you have to ask yourself whether the setting is interesting. Often it’ll be uninteresting, in which case you need to change things up somehow.   
    * Example where it’s uninteresting: If you’re looking for safe Player-1 improvements, then one way to achieve this is to force the game to result in Player 1’s favorite outcome (one of the outcomes in which Player 1 receives the highest utility). Many interventions obviously allow this. For instance, if you can bribe all other players (at no cost to yourself and without budget constraints), then you can achieve this. This is not so interesting.

Now let’s get serious and consider the following two problems:

* Given any game and an intervention, does the intervention induce an SI?  
* Given any game, does there exist an intervention that induces an SI?

The ultimate answer(s) for both of these questions are:

* A characterization, i.e., results of the form  
  * “There exists an SI (under the given intervention) on game G if and only if XYZ.”  
  * “A given intervention on G is an SI if and only if XYZ.”  
* An algorithm, especially an efficient algorithm  
* A computational hardness result, e.g., a result showing that deciding whether an SPI exists in a given game is NP-hard to decide in the given setting.  
  * Note that NP-hardness results automatically rule out the existence of specific kinds of characterizations, namely those that would induce an efficient algorithm.

Some general hints:

* Even if you’re ultimately proving an NP-completeness or [graph-isomorphism-completeness](https://en.wikipedia.org/wiki/Graph_isomorphism_problem) result, it’s often useful to give a characterization that in some sense spells out how to use the assumptions. For example:  
  * (The following is basically Lemma 3.1 from [Sauerberg et al. (2026)](https://arxiv.org/pdf/2505.00783):) Let’s say your assumptions are the above “default ones”. Let G’ and G be normal-form games. Let R and R’ be the games obtained from G’ and G by iteratively removing all dominated actions. Then game G’ is an SPI on G if and only if one of the following holds:  
    * There is a Pareto-improving isomorphism from R to R’ (i.e., an isomorphism from R to R’ that maps each outcome in R to a Pareto-better outcome in R’).  
    * All outcomes of R’ are Pareto-better than all outcomes of R.  
* The following generic (i.e., not directly SPI-related) complexity results are useful:  
  * Deciding whether two normal-form games are isomorphic is [graph-isomorphism (GI) complete](https://en.wikipedia.org/wiki/Graph_isomorphism_problem). ([Gabarro et al. 2011](https://www.sciencedirect.com/science/article/pii/S0304397511006323)) (This is relevant for deciding whether a given (instance of an) intervention induces an SI.)  
    * Usually you need to consider some sort of variant of the isomorphism question rather than the isomorphism question itself. But lots of variants of this problem on normal-form games are also GI complete. For instance, consider the following (cf. Appendix E of [Sauerberg and Oesterheld 2026](https://arxiv.org/pdf/2505.00783)):  
      * Deciding whether there is an isomorphism that increases, say, a given player’s utility or that Pareto-improves everyone’s utilities.  
      * The restriction of the game isomorphism problem to games without dominated strategies.  
      * Deciding whether there is a set of bijections on the action sets that increases, say, everyone’s utilities (potentially without being an isomorphism.  
    * An example of a GI completeness result is Theorem 3.2 of [Sauerberg and Oesterheld (2026)](https://arxiv.org/pdf/2505.00783).  
    * What if we move beyond normal-form games?  
      * Extensive-form games: As noted above, there are some prior papers discussing how to define isomorphisms in extensive-form games. It seems like there are multiple possible approaches to this definition. As far as I know, there are no known complexity results. My guess is that under some definitions extensive-form game isomorphism is also GI-complete.  
      * [Gabarro et al. (2011)](https://www.sciencedirect.com/science/article/pii/S0304397511006323) analyze the game isomorphism problem for other game classes as well, such as circuit games (i.e., normal-form games whose payoffs are represented by a circuit rather than a table).  
  * Let’s say you have a normal-form game G and a second normal-form game G’ (with more actions for each player than G). It’s NP-complete whether G’ has a subgame that is isomorphic to G. Call this the subgame isomorphism problem.  
    * Continuing the above connection between graph and game isomorphisms: This problem is a bit like the [subgraph isomorphism problem](https://en.wikipedia.org/wiki/Subgraph_isomorphism_problem), which is NP-complete. In some cases it might be more useful to reduce from the subgraph isomorphism problem than from the “subgame isomorphism problem” (above).  
    * Again, you’ll usually be interested in some sort of variants of the subgame isomorphism problem. Many variants of this problem are also NP-complete. E.g., asking whether there is a Pareto-improving isomorphism instead of asking whether there is *any* isomorphism; restricting G to games that have no dominated actions.  
    * Examples of using this result:  
      * Theorem 3.3 of [Sauerberg and Oesterheld (2026)](https://arxiv.org/pdf/2505.00783) (NP-completeness of deciding whether disarmament SPIs exist)  
      * Theorem 9 of [Oesterheld and Conitzer (2022)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf) (NP-completeness of deciding whether utility function SPIs exist)  
* Again, think about linear programming\! For example applications of linear programs for SPIs, see:  
  * Section 4 of [Sauerberg and Oesterheld (2026)](https://arxiv.org/pdf/2505.00783)  
  * Section 5 of [Oesterheld and Conitzer (2022)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf)

##### 5.2 Other results

* Optimizing over SIs: Especially from a computational perspective, it’s natural to ask not just whether an SI exist but also how one might identify the best SI.  
  * For an example of such results, see Section 4 of [Sauerberg and Oesterheld (2026)](https://arxiv.org/pdf/2505.00783).  
  * In general, one conceptual difficulty is that it’s hard to formulate reasonable objectives over SIs. (The section referenced in the previous bullet point basically assumes probabilistic beliefs over outcomes for the purpose of optimization.)  
  * Some optimization questions aren’t that interesting. For instance, if deciding the existence of an SI is NP-complete, optimizing over SIs w.r.t. an efficiently computable objective will typically also be NP-complete. (That is, deciding whether there is an SI that achieves an objective value of at least y will be NP-complete.) So there’s typically little point in considering the optimization version of an NP-complete decision problem.  
  * A related question is: How can we find an SI that cannot further be SIed upon. That is: Let’s say the default game is G and we have some set of games **G** that we can choose a game from to be played instead of G. Then how can we find a G’ in **G** s.t. G’ is an SI on G and there is no G’’ in **G** s.t. G’’ is an SI on G’?  
* How often do SIs exist under the given intervention? That is, if you sample a game according to some process, then what fraction of the time will this game have an SI under the given intervention?  
  * There are some moderately interesting analytical results one can sometimes prove.  
    * Let’s say you generate two normal-form games by sampling each entry in the payoff matrix i.i.d. from \[0,1\]. Then the probability that one of the games is a non-trivial SPI on the other under the “basic assumptions” (based on dominance and isomorphism) is 0\.  
      * Basically this is just because a pair of randomly generated games is isomorphic with probability 0\.  
    * Under many modes of intervention, some kinds of non-trivial SIs exist with positive probability. E.g., a game with utilities sampled uniformly from \[0,1\] has utility function SPIs (the kind of SPI studied by [Oesterheld and Conitzer 2022](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf)) with probability greater than 0\.  
  * Mostly one presumably has to run computational experiments, though.  
* In lieu of a full characterization, one could try to give sufficient or necessary conditions for the existence of an SI. (That said, I struggle to think of an interesting example of such a result that isn’t close to a full characterization.)  
* Comparing the strength of different interventions, i.e., give results of the form: If intervention mode X induces an SPI on game G, then so does intervention mode Y. And negations thereof, i.e., results of the form: There are games G  in which intervention mode X allows an SPI on game G but intervention Y does not.  
  * These results haven’t played that large of a role in the literature so far because the results are often pretty obvious. It also requires introducing multiple modes of intervention (and in light of the previous sentence) multiple interventions that are substantially different.  
* Depending on your paper, it may also be interesting to consider the “S(P)I selection problem”.  
  * The SPI selection problem is described in Section 6 of [Oesterheld and Conitzer (2022)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf). Generally it’s just the problem that there might be multiple SIs and in particular “incomparable SIs”. (That is, it may be the case that there are two games G’ and G’’ such that G’ and G’’ are both SIs on G, but G’ is not an SI on G’’ and G’’ is not an SI on G’.) In a real-world situation, the principal then has to decide between these SIs somehow.  
  * The SI selection problem is especially relevant in settings where the principal is constituted by a group of entities with conflicting interests (as is the case in [Oesterheld and Conitzer (2022)](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf)). In this case, the SI selection problem becomes a sort of bargaining problem and might be hard to resolve. Different players might try to insist on different SPIs. This might be an obstacle to the use of SPIs.  
  * For assessing how much of a problem the SI selection problem poses, you can ask various questions about what the set of SIs looks like:  
    * The SI selection problem goes away, of course, if there is just a single SI or more generally if there is a single G’ that is an SI on the default game as well as on all other SIs on the default game. For instance, the Demand Game from Oesterheld and Conitzer (2022) has a single utility function modification intervention SPI. Under most modes of interventions, there sometimes will and sometimes won’t be multiple different SIs.  
    * For the S*P*I selection problem in particular, one important question is whether (among SPIs that cannot in turn be safely improved on) the SPI that is worst for, say, Player 1 is still strictly good (rather than just neutral) for Player 1\. If this is the case, then even if Player 1 only gets their worst SPI, Player 1 still benefits from the use of SPIs. Consequently, it’s clear that Player 1 can benefit from the use of SPI. Again, under most interventions, whether this holds (whether the worst-for-Player-1 SPI is still good for Player 1\) will depend on the game. However, in some cases, one can show that there always exists an SPI that doesn’t help, say, Player 1 at all.  
    * Perhaps less importantly: Is the set of SIs convex? Bargaining over convex sets is typically somewhat different from other kinds of bargaining (e.g., because “compromises” in between proposed outcomes always exist and because standard bargaining solutions identify unique payoff profiles).

  


* Here are some other miscellaneous results that I wouldn’t know how to sell by themselves; they might still be useful, e.g., for proving other results or for getting a general understanding of what’s going on.  
  * “Composing SPIs”: If intervention A and B both induce SIs on a given game G, then are there natural ways to combine A and B that yield an SI on G?  
  * Results about comparing games in terms of whether they admit an SI. E.g., one can have results of the following form: Let G and G’ be two games that stand in some relation to each other. Then if there’s an S(P)I on G, there’s also an SI on G’.  
    * E.g., here’s a relatively uninteresting result: Let G be a game. Let R be the game obtained from G by iteratively removing strictly dominated strategies. Let G’ be a game with the same action sets as G and let G’ also reduce to R (with the same payoffs) under iterative removal of strictly dominated strategies. Further, let any outcome in G’ outside of R be Pareto-better than its corresponding outcome in G. Then if G has a utility function SPI, so does G’.

#### Step 6: Extending the paper

One risk with the above is that you end up with a very “small” paper, e.g., a paper that proves only a single result that isn’t so hard to prove. In general, whether a paper is “too small” is hard to judge, unfortunately.

For new researchers, I’d like to note that a common problem with first papers is including too many different ideas and thus making the paper hard to read. I discuss this a bit in the next section.

With all those cautions out of the way, here are some ideas for making the paper bigger:

* Generally, try to go back through the steps and see if you can “add” something that is closely connected to what you already have and that adds new challenges. Some examples:  
  * In general, consider other types of preferences. E.g., instead of just considering safe Pareto improvements, consider “safe social welfare improvements”.  
    * Keep in mind: If you currently show a *hardness* result for generic/arbitrary preferences, then a natural question is whether hardness persists if you *restrict* the preference model. Conversely if you give an efficient algorithm for a *specific* preference model, a natural question is whether efficient algorithms also hold for other preference models.  
  * Consider variants of the intervention type:  
    * For example, if your intervention is paying players conditional on a particular outcome, then also consider the following:  
      * Paying players only based on their own actions  
      * Paying players with budget constraints  
      * Only paying players in outcomes that our assumptions (elimination of dominated actions, …) imply won’t occur. (This is a bit similar to the concept of 0-implementation in [Monderer and Tennenholtz’ (2004) k-implementation paper](https://arxiv.org/pdf/1107.0022) and off-the-path-of-play payments suggested by [Geffner and Tennenholtz (2024)](https://arxiv.org/pdf/2312.14745).)  
  * You can also adjust the class of games under consideration:  
    * There are lots of minor changes that you should probably consider. In particular, if one proves a hardness result it’s very typical (not just in game theory but for hardness results in general) to consider restrictions on the set of games and then ask whether the hardness result continues to hold. In some sense, this can also be viewed as asking which aspects of the setting “drive” the hardness result.  
      * What happens if you restrict attention to 2-player games? E.g., if you have NP-hardness results, do they continue to hold if you restrict things to 2-player games?  
      * What happens if we bound the number of actions? (E.g., if the problem is NP-hard for 2-player games, is it also NP-hard for 2-player games in which we can only vary the number of actions that Player 2 has and Player 1 has a constant number of actions.)  
    * E.g., if you currently show an NP-completeness result for normal-form games, you could consider also showing the result for extensive-form games. That said, I think this is slightly less natural than the above, because it means that you’ll have to introduce multiple game formalisms, which can make the paper a bit bulky (see below).   
* If your main result is currently a hardness result, then it’s generally good to ask: Is there some way to modify the setting to make the problem tractable?  
  * All of my three published (as of late 2025\) papers on SIs ([Oesterheld and Conitzer 2022](https://www.andrew.cmu.edu/user/coesterh/SPI.pdf); [Sauerberg and Oesterheld 2026](https://arxiv.org/abs/2505.00783); and, less centrally, [Oesterheld and Conitzer 2025](https://cgi.cse.unsw.edu.au/~eptcs/paper.cgi?TARK2025.22.pdf)) give some mix of hardness results and tractability results in related settings.

### High-level considerations re whether this makes for an interesting paper?

Across making major decisions in the above steps, you’ll have to ask yourself whether these decisions jointly result in an interesting paper. We’ve already addressed the “size” question in Step 6\. And I’ve described various considerations related to the specific steps above. I here discuss various issues at a higher level. These things are useful to keep in mind whenever making high-level decisions about the paper. Some of these considerations also apply not just to papers about SIs but to papers in general.

* Generally you’ll need to be somewhat focused on a single novelty. Readers (and conference reviewers) don’t like it if you spring ten unrelated new ideas onto them, relative to prior work.  
  * Example of something that is a little too “all over the place” would be if in a single paper you do all of the following new things relative to prior work: Considering extensive-form games instead of normal-form games, considering the default assumptions but adding an assumption that tells us that under some assumptions subsidizing a particular action makes that action more likely, considering only symmetric games, and considering mixed disarmament.  
  * Above I already mentioned the following as a combination of novel ideas that works quite well: considering outcome-conditional subsidies as a mode of intervention (which is new relative to prior SI work) and considering a new outcome correspondence that allows you to compare Chicken with a version of Chicken where Player 1 gets an extra utilon in the outcome (Dare, Dare).  
  * Whether different novelties are closely related is often subjective and reader perceptions might vary depending on what/how much you explain. Often different novelties are closely related (e.g., driven by the same motivation) but you will have to explain the relationship for the reader to be able to understand this.   
* I imagine (future) SPI papers to often be combinatorial in nature. That is, the questions you ask have various aspects that you vary and you can consider different combinations of these settings. If so, you should aim to consider all combinations.  
  * Here’s an example:  
    * Let’s say for Step 1 (game classes) you consider n-player and 2-player normal-form games. For Step 2 (mode of intervention) you consider payments under three different budget constraints – call these A, B, C. For Step 3 (assumptions), you just use the default assumptions. For Step 4, you consider social welfare and being aligned with Player 1; subtracting in both cases the payments you have to make. You’re interested in two kinds of complexity results: deciding whether a given intervention (specified by a profile of payments) induces an SI and deciding whether an SI intervention exists.  
    * Now this gives rise to a large number of different questions: 2 \[n player, 2 player\] x 3 \[budget constraint A, B, C\] x 2 \[SW; alignment with Player 1\] × 2 \[deciding existence; deciding given intervention\] for a total of 24 questions\!  
    * If you introduce all of these different setups, you should typically consider all of these combinations\!  
      * There are some exceptions. There are cases in which some combinations just aren't well motivated. You then have reasons to leave those out.  
      * In practice, you usually don’t need 24 separate proofs, though.  
        * Often essentially the same constructions can prove a bunch of results at once.  
          * E.g., in the original utility function SPI paper, a single construction shows the NP-hardness of deciding both the existence of unilateral and bilateral SPIs.  
        * Some results directly imply other results. E.g., a problem is NP-hard for 2-player normal-form games, it is also NP-hard for general n-player games.

Other points:

* Keep the results-to-formalism ratio high\! From a high-level perspective, what a reader “gets out of” your paper is the results. Reading about notation, definitions, etc. is an up-front investment that the reader is forced to make .  
  * In a conference paper (for a conference like AAAI, AAMAS), you’ll have 7–10 content pages. (Typically you get to move proofs to the appendix.) It’s typically bad to have, say, three pages of technical setup, background and definitions. Aim for one to two pages.  
  * In relatively conceptual papers (including many papers about SPIs) there will be parts of the paper for which it is unclear whether these will be the setup (up-front investment) or the payoff.  
    * For instance, this applies to:  
      * New assumptions about outcome correspondence  
      * Various lemmas  
    * While in many cases it’s up to the reader’s/reviewer’s whim, it’s also often up to the writer what aspects of the paper are understood as contributions.  
      * In some cases, it’s a matter of adding/changing a single sentence. E.g., “our first contribution is to introduce two new outcome correspondence assumptions” versus “In Section 2 (‘Preliminaries’), we introduce normal-form games, the SI framework and two new outcome correspondence assumptions.”  
      * In some cases, you should consider adding content to “sell” a new contribution. For instance, to “sell” a mode of intervention, you can argue that it’s particularly practically applicable. To “sell” an assumption, you could similarly show that it allows constructing SIs in many practical cases. You’ll have to decide whether “selling” some of the content better is worth the cost of space.  
  * Some general ideas for improving the results-to-formalism ratio:  
    * Some content can be removed entirely (though you might also consider just moving it to the appendix)  
      * There are usually lots of minutiae of the setup that you might be inclined to discuss and explain but that the typical reader won’t have the patience for. (If anything they might be interested in these minutiae once they’ve read the paper as a whole. But they won’t be interested in them before getting to the main points of the paper. Although people mostly don’t read papers linearly, you should still allow for a linear reading of the paper.)  
        * For instance, there are often lots of subtleties to outcome correspondence assumptions: How should the isomorphism assumption deal with the case of multiple isomorphisms? Why do we have to restrict the isomorphism assumption to games that don’t have any dominated strategies? Etc. Most readers typically won’t care about these.  
      * You might think that since most of your readers will know basic game-theoretic concepts (such as normal-form games, Nash equilibria), you don’t have to define these concepts in the paper. It turns out that generally you’re expected to introduce these (in the main text) anyway, though\! (Why\!? Mainly to introduce your specific notation and terminology, e.g., what letter you use for action/strategy sets, whether “dominance” by default refers to strict or weak dominance in pure or mixed strategies.) That said, you should be very economical with these introductions.  
    * A lot of content can be moved to the appendix.  
      * A lot of experimental details should typically be in the appendix.  
      * Typically proofs will have to go to the appendix, although giving proof sketches in the main text is desirable.  
      * If you use a complex but intuitive and widely known game model (like partially observable stochastic games, extensive-form games), consider moving some details of the game model to the appendix if they’re only used in proofs. E.g., you might consider moving the definition of the expected utility of mixed strategies in an extensive-form game into the appendix.  
  * As mentioned earlier, considering multiple very different formalisms for games – e.g., normal-form games and extensive-form games – usually means that you’ll have relatively much setup. Other combinations of setups are relatively easy to handle, though. E.g., having multiple representations of normal-form games is reasonable.  
    

### Getting help from me

If you’d like to use this guide to work on SIs (as per this guide or otherwise), feel free to email me to ask for help (e.g., to ask for comments on a draft). Obviously I’m very enthusiastic about this research direction. I can’t promise to reply to every email, unfortunately. (And, of course, even if I do reply and give it my all, my response might be useless.) To maximize the chance you get a response, it’d be helpful to signal that you’re somewhat serious about the project. For instance, I’m very likely to respond if you already have some notes written in LaTeX with some results. Also, I sometimes get extremely busy for a few days and am not the best at managing my inbox. If you don’t get a reply after a few days, please feel free to ping me after some time. You could also consider contacting Nathaniel Sauerberg.

### Acknowledgments

I thank Nathaniel Sauerberg, Emery Cooper and Alexander Kastner for comments on this document.