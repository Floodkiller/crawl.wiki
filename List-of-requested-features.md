List of requested features goes here (as well as my feedback on what needs to be done to implement and likelihood of implementation in the near future).  Feature is not guaranteed to go in unless it receives majority approval from the SA Crawl thread.

*=My notes
***
pakellas 5

*Should be relatively easy to trace back and revert, although commits are spread out over a long period of time.  However, wand stacking/rod removal makes recharge and megacharge weird, need to come up with how they will work properly before implementing.
***
rods 1

*Should be easy to revert, but what to do with wands of same type?
***
scrolls of recharging, 2

*Simple revert, but need to revise how recharging works with wand stacking.
***
fun wands [removed 0.18-0.20] 4 

*Simple revert.
***
mountain dwarfs [removed 0.10] 2 (with some changes)

*Too old to revert, will need to implement from scratch (but species with no special abilities is relatively easy).  Need to convert old aptitudes into the current system.
***
high elf's [removed 0.20] 5

*Easy revert
***
sludge elf's [removed 0.13] 2 

*Should be easy to revert (but I never played SE, so I need to look up if they are just apts or have special abilities)
***
good nemelex [removed 0.15] 1

*Pretty tough revert, lots of systems to put back in. Rework would also be tough. May put this off for later to look into.
***
pandemonium pizza 2

*Easy if food sticks around (make all food pizza???); maybe an rcfile option for food name?
***
fulsome distillatiion / evaporate 1

*Tough due to corpse changes, will need a rework for either
***
poisonous cloud [0.20] 1

*Should be simple
***
phase shift [0.18] 2

*Should be simple
***
singularity [0.17] 5

*Slightly less simple, but probably still doable.  Would need to look into how it works to make significant changes past implementation.
***
crown of eternal torment 5

*Should be simple
***
purple chunks 4

*Recent removal, so pretty simple
***
permanent-buffs 3

*Might take some work to rip from Hellcrawl and implement, depending on how reliant on Hellcrawl specific code it is.  Charms reform otherwise is pretty tough to design, so leave that for later if permabuffs is a no.
***
remove food 2

*Same as above, depends on Hellcrawl implementation
***
restore ability potions 2

*Should be simple (but need to work out spawn weights)
***
norris 3

*Should be simple
***
revert tomb changes (or remove tomb) 4

*Hatch revert should be simple, actual rework is going to be tough.  Removal may be simple/hard, not sure.
***
boulder beetles 3

*Should be simple, maybe???
***
revert ogres or change apts 4 (but kept even with M&F and pollards - Tollymain)

*Super simple
***
remove vault rune lock 2

*A bit of work to find the lock code, but simple
***
felids can wear hats and cloaks 3

*Semi-simple (loosening slot restrictions on species)
***
octopodes can squeeze into helmets? 1

*Wearing helmets is simple, special gimmick not so much
***
jiyva becomes a temple god 1

*Simple, need to revise Temple maps/overflow to include Jiyva
***
more crabs +1000

*Takes time and vague, create a specific implementation
***
HAMMERS. Make Yiuf Great Again

*Might take a bit to track down hammer code
***
Why are miscasts even still in the game isn't losing your turn and your MP enough punishment

*I could probably rip contam out of miscasts easily, but ripping out miscasts entirely might take some work
***
Another two things I'd like to see come back are book amnesia and the spellpower boost to dragon's call while in dragonform

*Dragon call boost should be easy, book amnesia I would have to track down (and I wonder if it could be easier)
***
Oka changes???

*Needs to be more specific about what to be done before starting, and may turn complicated.
***
New muts???

*Will take work to implement, so work on designs until one has a specific design to be voted upon and I will look into putting it in depending on how complex it gets.
***
Baelfully baaing sheep + Xom interaction

*Does this mean bring back normal sheep? Please clarify. Otherwise, should(?) be simple (either to dream sheep or adding back in sheep to do both).
***
Missing backgrounds???

*Clarify which backgrounds need to be brought back.  Recent ones (DK) should be relatively easy, old ones (paladins) might need more details to bring up to current version (see mountain dwarf comments)
***
Feature Request: Donald

*But he's still in the game.  Do you mean Wiglaf?
***
Virulence/Poison reform

*New spells/reform is hard, so I'll probably put this off till later with a specific design needed.
***
Item Destruction

*I'm being fair and unbiased by including this.  Might take a bit of time to work through and reimplement all systems related to this.
***
Post angrily at me if I missed something.  Survey going up soon.