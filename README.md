# CYBERPUNK TOWER CROWLER

**0.34.4 · Godot 4.6.3 · Solo and two-player online co-op**

[**Download the Windows game without signing in**](https://github.com/Raicri/cyberpunk-tower-crowler-releases/releases/latest/download/Cyberpunk-Tower-Crowler-Windows.zip) · [All versions and patch notes](https://github.com/Raicri/cyberpunk-tower-crowler-releases/releases)

The first link always downloads the latest public Windows release from GitHub. Extract both files into the same folder and run **Cyberpunk-Tower-Crowler.exe**. Both players need the same version for co-op.

The [development archive](https://github.com/Raicri/cyberpunk-tower-crowler/releases) and game project remain private. Public release tags point to an empty Git history with no project files.

## The Telling Blade · 0.34.4

Watch the hand that holds the weapon. Between Kain’s operating theatre and the Ivory Throne, eight opponents now move in ways that give away their next attack.

![Rei Arakawa lowers her fans as she addresses Daigo and Roxy in the Ivory Throne](campanha/v0.34.4/White-Crane.png)

### Kain · Floor 10

Kain sets his feet and changes the lead blade between cuts. Each of his twelve moves has its own preparation, strike and recovery. The echoes follow his blade work, the claw holds the captured hero and his feet come down as the leap ends. Watch what happens to his posture when the implants fail.

### The Ivory Guard · Floors 11–14

| Opponent | What to watch |
| --- | --- |
| Talon | Two quick cuts, a long hold and a crossing finish. His counter is a single cut. |
| Needle | The bow bends as she draws. Watch the second reach when the arrow comes back. |
| Bastion | Both arms move the shields. Break his guard and you can see his fists. |
| Origami | Her sleeves fall behind her hands as she directs the two paper cranes. |
| Widow | She tucks her knees to leap. The six hooks open again before the second impact. |
| Magistrate | He brings both hands to the sword, braces and commits to a long swing. |

Each fighter has a separate stride, stagger and fall. The health bars leave space for the bow, scarf and highest paper crane.

### Rei · Floor 15

Rei’s fans open leaf by leaf. Her shoulders turn before the wings follow. The katana changes her stance, her footwork and the way she recovers after a missed swing. The new poses carry through the introduction, phase changes, echoes and all five beats of the Final Lesson.

The game still checks hits and parries on the same frames. We replayed 174 solo and co-op campaigns with the same seeds and pilots. All 2,396 floor summaries matched the previous release. Both players should install **0.34.4** for matching animations. The network protocol remains **47**.

## Footwork · 0.34.3

When a sniper lines up a shot, keep swinging and step out of the beam. Daigo can now move his feet while the blade stays on target.

### Stay in motion

- Both heroes can steer as soon as dash protection ends. That gives you back **200 ms of movement** during recovery. You can also move as soon as the parry window closes. Attack timing, cooldowns and invulnerability stay the same.
- **Daigo** can reposition during all three cuts and the heavy slash. He steps lightly during the windup and moves faster as he recovers. The sword keeps its original direction and forward step.
- **Roxy** walks at one steady speed through a burst. She still slows down to charge plasma and cannot sprint while firing.
- The left stick responds to smaller movements. The street camera keeps fractional movement between frames for a smoother pan.

### Catch your breath in the lift

The first trip up to a new street restores **50% of each living hero’s maximum health**, including the trips from Briggs to 06 and Kain to 11. The lift shows what you’ll recover. Arrive at **05, 10 or 15** with full HP. If you have zero spare revives, you also get **one**. A partner who is already spectating still needs a Second Heart.

The lift uses your current maximum after implants and upgrades. You can’t repeat the heal by travelling back or reconnecting.

### One more step out of the firing line

Scope, the training Marksman and the Hound’s Kill Shot give you **100 ms more** between aim lock and impact. They stop tracking at the same time as before. After the Hound’s second click, his sight now stays on the actual shot line.

Use **0.34.3** on both PCs for online play. This update uses protocol **47**.

## Bring Them Home · 0.34.2

The lift is open. Your partner has 12 HP. Do you head straight for the boss, or take the side passage in search of a green cross?

### A reason to take the long way

Enter a new street with both heroes alive and you get one extra chance to find a **small medkit** if there’s room for one. The roll starts at **18% on floor 01** and rises by two percentage points per floor to **44% on floor 14**. Look off the shortest path first. A street still holds at most two kits. Each one heals both living heroes for up to half their max HP. Returning to a floor preserves what you left there.

If your partner is out of lives, the team gets **one guaranteed Second Heart offer per run** on the first eligible Black Market reroll. Save enough to pay for both the reroll and the Heart. With the first reroll that’s 25 + 350 Credits. You still choose whether to buy it and who receives it. An existing or sold Heart in your stock leaves the guarantee for another opportunity.

Co-op damage stays at **67%** even with one hero left. Solo supplies, boss health and arena medkits stay the same.

### Two attacks to watch

![Roxy stands in Scope’s locked beam with arrows pointing to either side](campanha/v0.34.2/Scope.png)

**Scope** tracks you while the laser is dashed. When the beam turns solid and **LOCKED** appears, move sideways. The arrows show the way out.

![The leading edge of Bastion’s wall turns cyan as it reaches Daigo](campanha/v0.34.2/Bastion.png)

**Bastion** now marks the leading edge of the moving wall. It turns cyan when a parry can catch the hit at your position. Check your cooldown before committing.

### Fixes

- Both players arrive together after voting to revisit a cleared street in the Ivory Garden, even when the next street is only partially cleared.
- Roxy waits for a fresh attack press after a restart or resume.
- The Corrupted Shrine remembers new deaths to Rei, the Editor and all six Bounty Board targets. The guide after Rei points to the Ivory Garden.

Install **0.34.2** on both PCs for online play. This update uses protocol **46**.

## Second Heart · 0.34.1

Daigo is out of revives. Roxy finds a Second Heart on the Black Market. This time she can buy it for him.

### Bring your partner back

![Roxy selects Daigo to return at full health with a Second Heart](campanha/v0.34.1/SecondHeart.png)

When a **Second Heart** appears in your shop, choose who gets it before you pay the **350 Credits**. A living hero gets one spent revive back. A spectator returns to the fight beside the shop at full health with no spare revives. You can also buy a **Med Injector** or **Trauma Kit** for a living partner. A stolen item still goes to the thief.

### Read the attack

![The gold Wolf Rewind prompt replaces the Heavy meter in the Fight Club](campanha/v0.34.1/WolfRewind.png)

- Crowds no longer shove an enemy across the room while it winds up or strikes. Charges and other deliberate movement still work.
- **Blood Moon** follows the curve of the crescent all the way to its tips. An enemy touching the trailing edge can take a hit, even between frames. Each target still takes one hit per wave.
- **Wolf Rewind** lights up on Daigo’s HUD after a Golden Dash. Tap right click or K, or use Y or LT on a controller. You have 1.5 seconds after the dash. An early tap during the dash also works while you hold quick attack.
- **Oni** hearts stay on the ground for **4.5 seconds**, up from 2.5. Either player can collect one immediately.

### Shorter encounters

The six Bounty Board targets and the Editor in Dead Signal have about **15% less health**. Their attacks, rewards and special objectives are unchanged. Briggs, Kain, Rei and the Mammoth keep their health.

Install **0.34.1** on both PCs for online play. This update uses protocol **45**.

## The Last Passenger · 0.34.0

The clock says 06:00. All seventeen workers have clocked out. A brass rail in the Ivory Garden is still ringing.

![The freight gate in the Ivory Garden at six in the morning](campanha/v0.34.0/Gate.png)

### Four floors above Ward Ten

Wait at the landing on **11** to see where the last car stopped. On **12**, watch the relay while the crew talks. If either of you took a graft from Dr. Suture, listen for a different exchange. On **13**, Roxy gets a good look at the captain’s old haircut.

![Two lights on the brass rail in the Imperial Sanctuary](campanha/v0.34.0/Rail.png)

Keep a hand on the rail on **14**. If the reply sounds familiar, open the **Shift Log** and look back at the call panel on Floor 04. Use Tab then C, or R3 then Y on a controller. You can move straight through the district openings and catch up later.

### A duel with Rei Arakawa

![Rei takes the floor beneath a red sun](campanha/v0.34.0/Crane.png)

Rei has something to tell you before the first fan lands. Watch her hands. The fight keeps its original timing, including the five beats of the Final Lesson. A perfect last parry changes what she says afterward.

**Glass Garden** follows the streets. **White Wing** moves from plucked strings to clockwork percussion across the first three phases. The music drops away for the last lesson. A piano answers the silence in **Homeward**.

### After the fight

The campaign stays with the crew for one last scene on Floor 15. You can answer with a single press of light attack or just listen. Both players get a say, even if one is watching after losing their last life. The host can skip with Enter or A. Boss Trial keeps its short finish.

Both Windows editions use protocol **44**. Update both PCs to **0.34.0** before joining a room.

## Last Car · 0.33.0

At 05:55, a lift that has been dead for years gets a call from upstairs.

![Roxy finds a way into the foundry at the start of Last Car](campanha/v0.33.0/LastCar.png)

### Two ways to hear the story

Stay still at the start of floors 01 and 06 to watch the district open. Move whenever you like. The camera gives you the floor immediately. The other streets have shorter exchanges over the live game. Play as Daigo, play as Roxy or bring both of them and listen to what they leave out when they’re alone.

Miss a line? On an ordinary floor in the first two districts, open the map with **Tab**, then press **C** for the **Shift Log**. On a controller use **R3**, then **Y**. Read earlier entries with Left and Right. Solo pauses. Online, your partner can keep moving and taking damage closes the map.

![Briggs punches a time card before the morning whistle](campanha/v0.33.0/Clock.png)

### Listen for two knocks

The freight car, a punch clock and a missing name connect the first ten floors. Briggs and Kain have new introductions, phase cuts, combat dialogue and closing scenes. Try visiting the Illegal Surgeon before you reach Ward Ten.

![The freight gate opens onto the neon clinic district](campanha/v0.33.0/Admission.png)

The industrial streets play **Five to Six**. Listen for a pair of steel knocks over a low, steady beat. **Aftercare** turns that rhythm into glassy bells under the neon. Briggs’ **Double Shift** and Kain’s **One Finger** each have four movements. The music follows the fight. You can spend a minute on a phase or break through in seconds and still hear the next change at the right moment.

![Three images of Kain split across the visor as his fourth phase starts](campanha/v0.33.0/Split.png)

### The player title screen

![Daigo and Roxy frame the five choices on the player title screen](campanha/v0.33.0/Title.png)

Choose **Play Solo** for the campaign or training. **Online Co-op** puts hosting and joining together. **Hero Files** opens the character records. **Settings** remembers volume, music, mute and fullscreen. **Quit** asks before closing.

The public Windows build and the private development build share campaign saves and protocol 43. The development build retains Boss Trial and the labs. Developer shortcuts and trial rooms mentioned in older entries below apply to that build. Both editions can play the campaign and arena together on version **0.33.0**.

## The Perfect Student · 0.32.0

A golden line runs from Daigo to Roxy. Seven razor petals are coming back. You have two seconds to put Rei between you.

The White Crane keeps **5,300 HP in solo** and **6,900 HP in co-op**. This time she studies how you fight.

![Crimson Thread links Daigo to Roxy while Rei draws seven lanes across the garden](campanha/v0.32.0/Thread.png)

### The Ceremony

Red means move apart. Blue means close the distance. Gold means cut through Rei for 3% of her maximum health and a brief stagger. A solo fighter uses a lantern as the other end of the thread. Watch the arrows and the instruction over the arena.

A quick parry can stop a cut. Catch the end of the string to leave Rei exposed. Blocking one laser or deflecting a drone only protects the hero who caught it.

### The Moving Palace

Rei drops a screen between the two fighters. One duels her, the other has a laser to dodge. Hit both seals to reunite early. Watch the passage in the screen to see when Rei will trade sides. If the screen has no room to form, both heroes stay where they are.

![Rei takes on Daigo while Roxy dodges the laser on the far side of the screen](campanha/v0.32.0/Palace.png)

The ordinary moving screens can return a beam to its source. Land two consecutive reflections on Rei for **Mirror Execution**, a 6% hit.

### Broken Wings

**Death Sentence** marks the target in black and the rescuer in white. Intercept the beam and parry to destroy the firing drone. A perfect intercept also hurts Rei. If the rescue fails, three follow-up shots can still be dodged. A lone fighter can deflect the shot themselves.

![Roxy steps between the marked Daigo and a drone to intercept Death Sentence](campanha/v0.32.0/Sentence.png)

**Betrayal** remembers the attacks you actually used. For four seconds a copy of Daigo hunts Roxy while a copy of Roxy fires at Daigo. Tell your partner if you just fired a charged shot.

![Two gold holograms replay the party's attacks at the opposite hero](campanha/v0.32.0/Betrayal.png)

### A Student’s Promise

Rei remembers early parries, retreats and how closely the team fought. Look for an extended draw, a held swing, a closing cut, a circular sweep or a cleave aimed between the two heroes. During **Crossed Blades**, the second fighter can lead the phantom through Rei 0.7 seconds after the dash.

![Rei sends her echo toward the other end of the Golden Dash](campanha/v0.32.0/Crossed.png)

At **8% HP**, listen for five metallic beats. White allows a parry or a dodge. Red calls for a dodge. Wait for gold. Purple comes from the phantom. Defend all five and parry the last to break the katana. Missing a beat still leaves a path to victory.

![The fourth cut of the Final Lesson comes from a violet phantom](campanha/v0.32.0/Lesson.png)

Try **Boss Trial → 15 Rei** with F8 or RB. Press F7 to choose a build and F5 for unlimited revives. Both players need **0.32.0** for online play.

### How much harder is she?

We replayed the same 496 co-op arrivals with the highly accurate test pilots. They won **399 fights this time, down from 464**. When both heroes arrived alive, the win rate fell from **98.5% to 85.4%**. The typical winning fight took about 18 seconds longer.

A separate pass with less consistent reactions gave Daigo **39.7%**, Roxy **37.9%** and co-op **51.8%**. A pair that loses a fighter permanently still faces 6,900 HP. The survivor gets the single-hero mechanics. These are automated playtests using skills, upgrades and remaining lives earned during the climb. Real players will have different timings and strategies.

## The Ivory Garden · 0.31.0

Kain falls. The lift opens on a moonlit garden. On the other side of the water, a swordsman in a white mask waits for you to swing first.

Choose **Continue to Floor 11** to bring your build into the third district. Your party keeps its chips, forge work, grafts, pacts and remaining revives. A teammate who ran out of lives can keep watching.

![Daigo and Roxy meet the Magistrate and Talon beneath the lanterns of Imperial Sanctuary](campanha/v0.31.0/Guard.png)

### Four streets, six guards

| Floor | First encounter | What to watch |
| --- | --- | --- |
| 11 · Marble Gates | Talon and Needle | The third sword cut lands late. The arrow comes back. |
| 12 · Silent Courtyard | Bastion | Find a way around the shield wall or punch through with plasma. |
| 13 · Sakura Heights | Origami and Widow | Destroy the paper cranes. Keep moving after Widow lands. |
| 14 · Imperial Sanctuary | Magistrate | Break the command by killing its source. His parry faces forward. |

Stop at the entrance to **Sakura Heights** for a moment. Roxy has found a photograph of Daigo, taken before his hair turned white.

![Roxy finds an old photograph of Daigo and a young lieutenant in Sakura Heights](campanha/v0.31.0/Photograph.png)

All seven underground events can appear in the garden. The Fight Club has its own ring here. The lacquered chests and medicine bottles follow the same reward and healing rules as the other districts. Clear a street to revisit earlier stops, including locked vaults you couldn't afford the first time.

![The Fight Club entrance in the Ivory Garden](campanha/v0.31.0/Fight-Club.png)

### Floor 15 · Rei Arakawa, The White Crane

Daigo taught her how to use a sword. For the first three phases, she leaves it sheathed.

- **The Ceremony** opens with returning razor petals. Crossed fans mean Rei is waiting for you to hit her.
- **The Moving Palace** turns shifting walls into mirrors. Line up a reflected beam with Rei, then break the wall before it crushes you.
- **Broken Wings** gives the six drones numbered orders. Pass the mark to a teammate or ground it at a pillar when alone. A drone caught in another drone’s attack loses its turn.
- **A Student’s Promise** begins when the music stops. Watch her sword hand for the moves she learned from Daigo.

![The six wing drones take their places as a marked Roxy prepares to pass Royal Decree](campanha/v0.31.0/Orders.png)

For a quick fight, choose **Boss Trial → 15 Rei**. **F8** or **RB** changes the boss. **F7** opens the test build and **F5** enables unlimited revives. **Elite Lab** has all six guards. In **Event Lab**, select **Ivory Garden** to see a room without starting a campaign. Online partners both need **0.31.0**.

### How long is the climb?

We timed parties that started at floor 01, defeated Kain and reached Rei. The 937 arrivals averaged **4 min 59 s** from the start of floor 11 to the entrance of floor 15. Daigo averaged 5 min 13 s, Roxy 4 min 46 s, and the pair 4 min 57 s. Rei’s fight has its own clock.

The pilots carried the skills, forge upgrades and remaining lives they earned along the way. Active heroes entered Marble Gates with an average of **2.90 skills**. These are automated playtests with a mix of direct routes and exploration. Taking on optional fights or stopping to read can make your visit longer.

## Street health · 0.30.1

Regular enemies and elites on floors **01–04** and **06–09** gain **80% HP in solo** and **20% HP in co-op** over their own 0.30.0 values. A floor 01 Razor now has 160 HP alone and 132 HP against a pair. Guard, damage and attack timing stay the same.

Bosses, their helpers, event opponents and arena duelists keep their previous HP. In **Balance Lab → Tower → Street health**, you can change each mode independently. Set a multiplier to 100% to restore that mode's previous street health.

## Counterplay · Global balance

**0.30.0** · That Bulwark just missed you with its hammer. You have half a second and one shot left. Spend it on the shield or dash behind him and take some health back?

![Daigo prepares to strike an open Bulwark while Roxy charges a shot across Cinder Yard](campanha/v0.30.0/Counter.png)

Look for the mint **OPEN** timer. A direct hit during the first **0.6 seconds** of recovery deals **25% more damage**. A quick recovery can cut that window short. A parry or a guard break gives you the stronger **EXPOSED** opening.

Finish a street enemy with your weapon during either window to recover **8 HP solo** or **4 HP each** if you fight together in the same room. Elites count. Copies, passive kills, ring opponents and bosses stay out of the healing loop. In co-op you still deal 67% damage each. Ordinary enemies now have 24% more health and 10% more guard than in solo play.

### Floor 05 · Turn the factory against Briggs

![Daigo winds up at the glowing core while Roxy covers him in the Foundry](campanha/v0.30.0/Open-Core.png)

We kept Briggs's health. We changed how much of it you can take away with one good decision. Line up two clean crashes and the first phase is nearly over. A press hit takes half of phase two. Later, Daigo can risk getting close for **3.45×** damage on the lit side. Roxy can set up the overload from across the room.

### Floor 10 · Read the real dash

![The final Split Signal on the rooftop with the remaining neural seals visible](campanha/v0.30.0/Split.png)

Kain has **4,750 HP solo** and **6,100 in co-op**. Three clean parries can push him into Neural Overload for double damage. When a seal turns his health gold, save your next heavy for Split Signal. He starts the next chance to break a seal sooner if you have already reached the health limit.

### A shorter route through the side fights

Mammoth has less health and pays more Hype for a parry or perfect dodge. On a bounty, watch for the gold damage indicator. Catch Silk at the end of Reel In, interrupt Gravedigger's repair or send a round back through the Hound's visor. Each target has a different opening.

We tested the two versions on the same 50 maps for each of four play styles and three party choices, from the first street to a win or a wipe. That makes **1,200 simulated climbs** in the final comparison. The pilots keep their wounds, revives and chips across floors. They skip optional encounters, which we tested separately.

## Weapon Forge · The Last Blacksmith

> **Mako** “I thought I buried that blade.”
>
> **Daigo** “You did.”

![Mako lifts her visor as Daigo and Roxy watch the katana glow on the press](campanha/v0.29.0/Mako.png)

In **0.29.0**, bring Mako one of your equipped chips. You get two ways to change how it works. Keep the same slot and rarity. Each player can forge once per climb for **120 Credits**.

With **Blood Moon**, do you want to send three crescents down a corridor or let the first enemy you hit set off a ring of blades? Press **Tab** to watch the difference before you spend anything.

![Daigo compares Red Tide and Eclipse on the press in Industrial](campanha/v0.29.0/Katana.png)

Roxy has a different problem. The sniper who keeps walking out of **Orbital Strike**. **Lock-On** follows the first enemy hit by plasma. **Walking Fire** lands three strikes in a line. Try it when a squad comes through a doorway.

![Roxy previews Walking Fire against a line of enemies in the Neon workshop](campanha/v0.29.0/Walking-Fire.png)

**Three hammer blows.** Strike when the rings meet. Two perfect hits earn **Tempered** (+3%). Land all three for **Masterwork** (+5%) and Mako will lift her visor. The bonus applies to the forged skill. Even if you miss every beat, you keep the evolution.

**Blacksteel.** Parry a rifle round back at The Hound and finish a perfect **Open Season** contract. Mako recognizes the visor. Ask for the black and red finish on your katana or arm cannon. If you already forged this run, visit her again for a free fitting. The finish is cosmetic.

![Masterwork on Roxy’s Blacksteel arm cannon after three perfect hits](campanha/v0.29.0/Masterwork.png)

**Try all 18 evolutions.** Choose **F10 → Weapon Forge → Neon → Clear**. Walk up to Mako and press **E**. Select a skill with **↑ / ↓** and a path with **← / →**. Press **Enter** to review and again to start. Tap **Space** once per blow, then press **V** to fight with the result. On a controller use **RT**, **View**, the **D-pad**, **A** and **LB** respectively.

**Why the mold exists.** In 6,000 generated climbs, 1,049 players reached their first workshop without a chip. Mako now lets you take a free mold with **F** or **X**. Use **U** or **LB + View** in a cleared street room when you're ready. In the route simulation, players used molds for 1,707 of 4,044 evolutions. A separate set of 6,912 scripted street fights tested both paths against the original skills.

## Most Wanted · Bounty Board

Roxy looks up at the third poster. It has her face on it.

> **Roxy** “Wait. That’s all I’m worth?”
>
> **Daigo** “Yesterday, it was half.”
>
> **Roxy** “I’m making progress.”

In **0.28.0**, a board offers three contracts. Agree on one with your partner, then follow the lead through the streets. Each of you earns 60–120 Credits. A perfect job adds 50% to both payouts.

![A live feed replaces the third poster on a co-op board in Neon](campanha/v0.28.0/Most-Wanted.png)

**Rivet** runs for the drop. Hit him hard when he hands over the case. **Switch** sends out two doubles. Look down at the footprints before you fire. **Gravedigger** reboots the dead. **Silk** pulls you into razor wire. **Jackpot** steals a skill, then gives you a reason to kill him before you get it back.

![Rivet, Switch, Gravedigger, Silk, Jackpot and The Hound in a staged lineup](campanha/v0.28.0/Fugitives.png)

The sixth hunter comes to you. Sign **Open Season** and listen for two clicks. The second locks the rifle. You have 0.4 seconds to dodge, get a tank between you and the muzzle, or parry the shot back through **The Hound**’s visor. You can step in front of your partner and do it for them.

![Daigo reflects a sniper round into The Hound’s visor in Neon](campanha/v0.28.0/Open-Season.png)

**Try the reverse bounty.** Choose **F10 → Bounty Board → Neon → Clear**. Walk to the terminal, press **E**, then **Tab → 3 → Enter → Enter**. On a controller use **RT** for Event Lab, **View** at the terminal, **Y** for the second set of posters, then select the third and press **A** twice.

**The Blacklist** keeps each criminal’s identity, story, takedowns, best time and perfect jobs. Open your hero file on the title screen with **I → K** or **Y → RB**. Only campaign wins count.

Across 4,000 generated climbs, 3,237 had a board and 821 offered Open Season. Following a route can leave a board undiscovered. In 2,160 isolated fights, the pilots averaged 35 seconds per contract. In another 2,304 street fights, target priority made the biggest difference. With a squad still alive, the injured pilots collected 554 of 576 bounties by clearing the squad first and 276 by chasing the fugitive first.

## Dead Signal · The Missing Frame

Seventeen employees clocked in. The security camera lost one second. When the picture came back, the room was still full. The incident report lists no survivors.

In **0.27.0**, walk up to the monitor in **F10 → Dead Signal → Neon → Clear**. Press **E** or **View**, select **Reconstruct** and confirm with **Enter** or **A**. Look for three broken frames. Keep track of where everyone was standing.

![Seventeen employees on the security feed in Neon Surgery](campanha/v0.27.0/Missing-Frame.png)

**From the devlog** · We wanted two friends in the same room to disagree about what they saw. The reconstruction tracks where both heroes are looking. Try standing back to back after the second memory. Then turn away together. If a private message appears, ask your partner to read theirs out loud.

The Editor can record your attacks and play them back against you. At 10% health he offers a choice. Each participant decides independently. The six files you recover in Campaign stay in your profile across runs.

![Daigo faces the Editor during Fast Forward in the Industrial district](campanha/v0.27.0/Editor.png)

[Controls and outcomes](arena/README.md#dead-signal) · [4,000 routes and 2,160 combat trials](campanha/v0.27.0/README.md)

## Corrupted Shrine

Kagami knows who killed you. Watch the reflection beneath the violet gate, then ask what the machine remembers.

Choose **F10 → Corrupted Shrine → Clear** for a quick test. Walk to the diamond, press **E** or **View**, select a mask and confirm twice. Press **V** or **LB** after the ritual for a live combat drill. Try Roxy with Kitsune. Fire fully charged plasma through the group and move off the violet line before it cuts back.

[Three pacts and controls](arena/README.md#corrupted-shrine) · [Test report](campanha/v0.26.0/README.md) · [Combat results](campanha/v0.26.0/combat.md)

![Kagami chains Daigo's shadow during the Kitsune pact](campanha/v0.26.0/Binding.png)

## Illegal Surgeon

Roxy has one round left and a fully charged cannon. Would you give up 18 max HP to turn that shot into a railgun?

Find Dr. Suture at a cross on the floor map or select **F10 → Illegal Surgeon** from the title screen. Try **Dead Center** with Roxy in Neon. Use **E** or **View** at the clinic, select the third operation and confirm twice. After surgery, press **V** or **LB** to start a three-enemy drill with a single round left. Release plasma as the charge chimes.

[Graft effects and controls](arena/README.md#illegal-surgeon) · [Route, combat and co-op tests](campanha/v0.25.0/README.md)

![Dr. Suture's clinic and the operation preview](campanha/v0.25.0/Clinic.png)

## Fight Club

Open **Event Lab** with F10 or RT, select **Fight Club** and enter the room. Press **E** or **View** at the fist terminal. Pick a practice round with F or LB and change its modifier with V or RB. The first two rounds now use 80% and 70% of street health, with the original guard values. Try the fifth round to meet Mammoth straight away. Watch for both gloves to rise before each of the three Ground Zero impacts in Last Stand.

In Campaign either hero can register independently. Win a round and choose whether to cash out or risk the purse. If your partner heads back to the street, you can still take on the champion. Earn 400 Credits and an Epic skill by defeating Mammoth.

[Rules and controls](arena/README.md#fight-club) · [Combat, generation and network checks](campanha/v0.24.0/README.md)

![Daigo and Roxy in the Neon ring](campanha/v0.24.0/Ring.png)

## Black Market

Version 0.23.1 lowers the default roll from 45% to 32% on the eight ordinary floors. Replaying the same 3,000 routes as the original release generated 7,622 shops (2.54 per climb), down from 10,626 (3.54). The pilots visited 4,240 of those shops (1.41 per climb). These numbers measure map placement and route choices with simulated room clears. Individual runs can have fewer or more shops. To repeat the measurement, run `godot --headless --path arena --script res://testes/market_pilot.gd -- 3000` from this repository.

**Meet Kitsune.** Open Event Lab with F10 or RT, choose Black Market and approach the glowing badge. Interact with E, View or a click. Practice starts with 650 Credits, an injury and an empty revive reserve. Buy a Vital Chip, compare your new health bar and try a theft. Reset the drill for a fresh selection.

In Campaign, each hero gets a personal selection and wallet. The seller remembers purchases when the party returns to the floor. A theft risks closing the whole shop. A partner can refuse or let the vote time out.

[Stock, controls and risks](arena/README.md#black-market) · [Original 0.23.0 measurements](campanha/v0.23.0/README.md)

![Kitsune's Black Market](campanha/v0.23.0/Black-Market.png)

## Underground Events

Open **Event Lab** from the title screen with F10 or RT. Try **Weapon Forge** in Neon with the Combat condition. Defeat the guard, step onto the glowing badge and press E or View. You can also click the prompt. Switch districts to see Mako's other workshop.

Seven stations now appear across the ordinary streets. Explore separately in co-op and return to finish a team link. The Black Market offers trading and a heist. The Fight Club hosts five rounds of optional combat. Dr. Suture offers six hero-specific grafts. Kagami offers three cursed masks. Dead Signal lets you reconstruct a missing second of security footage. The Bounty Board posts contracts for six criminals. At the Weapon Forge, Mako can change one of your skills for the rest of the climb.

[Controls and generation settings](arena/README.md#underground-events) · [Test results and extension guide](campanha/v0.22.0/README.md)

![All seven Underground Events stations in Industrial and Neon](campanha/v0.22.0/Stations.png)

## Elite Protocol

Open **Elite Lab** with F9 or LT from the title screen. Pick an opponent and try one of eight modifiers or 24 compatible pairs. Try **Berserker + Aftershock** on Jackal first. Evade the lane and leave the pulse behind before closing in. Tune generation, attack effects and rewards in **F2 → Elites**.

[Elite guide and controls](arena/README.md#elite-protocol) · [Drill and campaign results](campanha/v0.21.0/README.md)

![A legendary Jackal attacks Daigo and Roxy in Nerve Vault](campanha/v0.21.0/Aftershock.png)

## Earlier updates

Roxy's plasma now strips guard on contact even from behind or while enemies attack or recover. Watch the cyan guard number and hold for 0.75 seconds for maximum pressure. Briggs has 4% less health in each of his last two phases. Kain gains 50 HP in both solo and co-op.

Daigo starts with 110 HP solo and 100 HP in co-op. Phantom Execution tracks moving enemies before the blade swings. Roxy's two Bullet Hell side rounds now deal 45% of a quick shot each. Both heroes keep their attack timings. [One Revive and playtest results](campanha/v0.20.1/README.md)

[Watch all nine Black Box skills](campanha/v0.20.0/Black-Box.mp4) · [Read the effects and build notes](arena/README.md#the-nine-skills) · [See the damage tests](campanha/v0.20.0/README.md)

On floor 05, [Briggs](#floor-05--briggs-the-foreman) stops to aim during Unstable Reactor, then follows you during Chain Cyclone. Dodge his last hammer blow and punish the lit side for 2.3× damage.

Explore side rooms for skills and scrolls. Use **E** or **View / Select** to open a chest, pay for personal vault access or revisit another cleared floor from the blue entry beacon. [Release notes and controls](campanha/v0.19.0/README.md) · [2,400 timed attempts](campanha/v0.19.0/Pacing.md)

![A legendary vault in Orchid Relay](previas/Vaults/8Loot.png)

Press **Tab** or **R3** to open the floor map. Both players uncover rooms for the whole party. The game pauses in solo play and stays live in co-op.

![A discovered vault and two unopened chests](previas/Vaults/8Map.png)

Dash or parry to interrupt an attack. Both defenses start immediately, including during a heavy or plasma charge. Rapid fire now runs at 3.16 shots per second. Watch the cyan arrows on Kain's ring. The opening changes direction between casts. [See the combat measurements and Kain previews](campanha/v0.18.1/README.md).

[Procedural streets and test results](campanha/v0.18.0/README.md) · [Local player profiles](arena/README.md#player-profile) · [Replay a seed](arena/README.md#reproduce-a-street)

Windows players should extract the whole ZIP and keep the EXE and PCK together. Use the same version on both PCs.

[Kain encounter guide](arena/README.md#floor-10--neon-surgery) · [Controls and co-op setup](arena/README.md) · [Kain test notes](campanha/v0.16.0/README.md) · [Redline test notes](campanha/v0.17.0/README.md)

![Daigo and Roxy face Kain and his three holograms in Neon Surgery](previas/Kain/Split-Signal.png)

Open [arena/project.godot](arena/project.godot) in Godot 4.6.3 and press F5. Choose **Campaign** to climb all three districts and fifteen floors, **Boss Trial** to face Briggs, Kain or Rei directly or **Arena** to practice. Switch heroes with A and D and open a profile with I. On a controller, use the D-pad and Y.

## Daigo's katana and second dash

Hold left mouse, J, X or RT to repeat Daigo's quick attacks. Each swing that damages an enemy's health, guard or armor fills one mark. At [two marks](previas/Katana/Two-Hits.png) you can dodge, miss, change rooms and take as long as you like to land the third hit. A [gold blade](previas/Katana/Ready.png) means the heavy is ready. Tap right mouse, K, Y or LT to spend it, or queue it as you make the final quick attack.

The [gold dash](previas/Katana/Impact.png) is earned on direct impact. Missing a heavy spends the attack and leaves the dash slot unchanged. Echoes and shockwaves cannot earn the reserve.

In combat, use your regular dash first and tap again to spend gold while the first one recharges. A gold lock on the HUD means Daigo is out of combat. Only regular dashes can be used until he gets close to an enemy or is under attack. Roxy fighting across the floor does not unlock his charge.

Taking damage clears partial hits, stored heavy and the gold dash. Both heroes have a [3.5-second parry cooldown](previas/Parry-35.png). See [the controls and attack values](arena/README.md#daigos-combo).

The [katana clip](previas/Daigo-Katana.mp4) and [previous combat demo](previas/Daigo-Combo.mp4) show earlier versions of the combo rules.

## District 02 · Floors 06–10

[Kain’s Crew](arena/README.md#kains-crew) now patrols floors 06–09. Watch Jackal’s blade, give Reverb’s returning disc room and slip through Lockjaw’s closing ring. Destroy Livewire’s stakes to help your partner. Look for the white streak when Mirage sends out a red double.

![The five animated street fighters in a staged Nerve Vault lineup](previas/Redline/In-Game.png)

[Interactive attack previews](previas/Redline/README.md) · [Balance Lab](previas/Redline/Balance-Lab.png)

Defeat Briggs in Campaign and choose **Continue to Floor 06**. Your surviving heroes keep their skills and remaining revives through [Neon Junction](previas/Kain/Neon-Junction.png), Ion Arcade, Orchid Relay and Nerve Vault. Look for moving electric rails and the gap in the advancing pulse. Take the lift on floor 09 to reach Neon Surgery.

### Floor 10 · Kain, The Redline

Use **Boss Trial** with F3, select **10 Kain** with F8, RB or the mouse, then play solo or host. The default trial includes a [Black Box on entry](previas/Kain/Entry.png). F5 enables unlimited revives and F7 opens the full build draft.

Watch the spinal implant, destroy red echoes and parry to trigger overloads. Follow the violet trail when Kain reverses. Move through the cyan gate in an electric fence or contracting ring. Rescue a teammate by hitting Kain from behind or landing a heavy attack.

At 15% HP the last phase, **Split Signal**, locks three neural seals. Look for white hair. During the split, each seal takes a parry against the real dash, one heavy or three direct hits. The second seal swaps Kain with a decoy before the line locks. The last marks the ground at each hero's feet. The fight continues until you break all three seals and defeat him.

The [original concept film](previas/Kain/README.md) is archived with its scripted ending. The playable finale has no countdown.

## District 01

On floors 01–04, Razor, Bulwark and Scope keep the 0.17.1 guard and damage changes. The 0.30.1 health multipliers apply after each mode calculates its base HP. On floor 04, a Bulwark can take down Roxy in three hits. See the [24 stat comparisons and simulated climbs](campanha/v0.17.1/README.md).

Scope introduces the first fight in Rain Market. Watch for steam jets and live grates in Ice Plant. Paired presses join them at Mirage Hotel. At Cinder Yard the current can reverse, split or travel in from both ends.

### Open rooms

Every new Campaign run builds twelve street maps with 8–12 rooms each. Follow the arrows or take a side route to a green cross. There can be zero, one or two medkits. Enter a room once to alert its squad. Enemies can follow you across bridges and around corners. Split up and each camera follows its own hero.

![Two alerted enemies are still pursuing the team at the lift](previas/Routes/Pursuit.png)

The lift starts open. Kill the enemies pursuing either hero and stand on it together for a quarter of a second. You can leave entire wings unexplored. After a lethal hit with no revives left, watch your partner climb and make their own Black Box choices. The team must still beat all three bosses.

Your local profile keeps your best floor and scroll balance when you switch heroes, hosts or runs. Scrolls start at zero. A scroll chest credits each active player separately. Five scrolls buy personal access to a legendary vault for this run. Reaching the end of the current demo leaves tower completion locked.

The [two-camera clip](previas/Open-Sectors.mp4) shows both views of the same Godot simulation side by side. It uses scripted controls in four staged encounters and has no audio. In online play each PC displays only its own view.

## Black Box

![The three katana upgrades in Boss Trial](campanha/v0.20.0/Daigo.png)

Ordinary ability chests let each surviving hero choose one of three cards. A full sweep averages two such chests per four streets. A [gold gate](previas/Vaults/8Pay.png) leads to a personal legendary draw. Boss entrances and lifts no longer award automatic cards. The new pool has [nine skills](arena/README.md#black-box), three for each hero and three shared. Try repeating a Blood Moon with a gold dash or calling an orbital beam with your last round. Each player can carry **four distinct skills**. A higher rank upgrades a slot in place. A full build lets you replace one skill or keep the set.

To try a full build now, select **Boss Trial** with F3, then click **Test Build** or press F7 or L3. Choose four skills and make one final upgrade, swap or pass. Switch pages with F and Shift+F or the shoulder buttons. In co-op, the host enables the draft and each player makes independent choices.

## Two-player rooms

Choose **Host Co-op** and send your partner the six-character code privately. They select **Join Co-op** and enter the code. Both players choose **Ready** to begin. The lobby shows the connection route and ping. If the direct connection fails, the game tries a relay. Keep both games open during a brief outage to resume the same run within 45 seconds.

Code rooms use the [public nohub and noray test services](https://foxssake.github.io/netfox/latest/hosting/). Both paths require IPv4 and UDP. Direct connection attempts can disclose IP addresses and the traffic is unencrypted. Use F6 for a separate direct IP connection. See the [player guide](arena/README.md#play-together-on-two-pcs) or [run your own directory and relay](online/README.md).

## Floor 05 · Briggs, The Foreman

![Briggs in the Foundry on floor 05](previas/Briggs-05.png)

Take the lift from Cinder Yard to The Foundry. Lure a charge into a powered generator, turn the hydraulic press against Briggs and cut off the technician's repairs.

In phase 3, Briggs pursues you quickly between attacks. He plants his feet as he winds up. Watch for Stampede and keep moving as he swings the chain. Demolition has up to three swings, with a slow, heavy finish. Watch for the hook if your partner is far away. Every completed sequence leaves an extra 0.3 seconds to rescue your partner or hit the glowing core for 2.3× damage, rising to 3.45× on direct katana hits.

When phase 4 begins you have 45 seconds left. Parry or interrupt him to turn the orange core gold. During the stun, hit it from any angle for 2.5× damage or 3.75× with a direct katana hit.

For practice, select **Boss Trial** with **F3** on the title screen. Use **F5**, **R3** or the [Invincible switch](previas/Invincible.png) before starting solo or hosting. Both heroes can die, revive and keep fighting as often as needed. Trial rewards stay separate from the campaign save.

[Encounter guide](arena/README.md#floor-05--the-foundry)

The [0.11.1 gameplay clip](previas/Briggs-0.11.1.mp4) shows selected attacks from phase 3 and an uninterrupted final phase in one co-op simulation. The [0.11.0 clip](previas/Briggs-0.11.0.mp4) shows the previous version of all four phases. It uses scripted player inputs and omits the audio. The live combat controller determines enemy moves, hits and phase changes.

## Balance Lab

From the private development title screen, use **F2** or **X** on a controller. You can also launch the game with `-- --balance`. Tune 870 settings across both heroes, enemies, combat, tower rules and underground events. Weapon Forge controls the price, strike timing and both finish bonuses. Bounty Board has 27 controls covering Open Season, payouts, the perfect bonus, duo health and each target’s stats. Kain has 27 entries covering health, pace, damage, overloads and rescues. Select an enemy to change its stats. District 01 interpolates between the first and fourth floors. District 02 uses five independent profiles, increasing movement speed and shortening recovery as you climb. Choose **11 – 15** above the hero list to edit the six members of the Ivory Guard and Rei.

- Search across tabs and compare overrides with **Changes**. Select a value to enter a number. Durations use seconds and round to whole ticks at 60 Hz.
- Choose **Save & close** to use your settings next time. Use **Copy** and **Paste** to exchange a JSON profile. In co-op the host sets the rules for the room. Guests keep their local profiles.
- On Roxy's tab, choose **Play warning** to hear the final three shots. With the default 20-round magazine, shots 18, 19 and 20 have a distinct electronic chirp. Heavy shots have their own sound.

[Player guide](arena/README.md#balance-lab)

## Two ways up

These are the default settings.

| Hero | Fighting style | Specialty |
| --- | --- | --- |
| [Daigo · The Iron Wolf](previas/Daigo.png) | Land three quick attacks without taking damage to unlock a heavy slash. | Deals 1.5× damage to ranged enemies. |
| [Roxy · Hotshot](previas/Roxy.png) | Kite enemies with rapid fire and save room for a reload after each heavy shot. | Heavy shots deal 2.5× guard damage to tanks. |

Watch the enemy wind up. Ground warnings appear during the last 60% of the windup. A broken guard leaves a regular enemy stunned for one second, and the guard stays down. A regular dash takes 62 ticks to recharge at 60 ticks per second.

Use version 0.34.4 on both PCs for protocol 47. By default in co-op, each hero deals 67% damage. The host chooses the game mode and the first hero. The guest takes the other hero. The menu pauses solo play. Online combat continues while the field guide is open.

In **Online Co-op**, the host can choose **Normal** or **One Revive** with the mouse, F5 or Y. In the development build, use F5 or R3 below **Host Co-op**. Normal gives each hero two revives by default. One Revive grants one per hero for the whole run. Check the lobby before confirming Ready. A reconnect keeps the current reserves, and a fresh run in the same room keeps the rule.

The Balance Lab preview uses scripted input in Godot to change the magazine to five rounds, fire all five in the arena and fire again after reloading. The shorter magazine applies only to the demonstration.

## Art and animation references

The menu portraits share [a new illustration](arena/arte/duo.png) based on both heroes' in-game designs. The playable sprites use the original eight directions. For Daigo's idle sheet, assign `Daigo-4x2.png` to a Sprite2D with 4 horizontal and 2 vertical frames. Use nearest filtering and an offset of (0, −44) with centering enabled. Each 128 × 128 cell has a foot pivot at (64, 108).

| Frame | Direction | Screen vector |
| --- | --- | --- |
| 0 | North | (0, −1) |
| 1 | Northeast | (1, −1) |
| 2 | East | (1, 0) |
| 3 | Southeast | (1, 1) |
| 4 | South | (0, 1) |
| 5 | Southwest | (−1, 1) |
| 6 | West | (−1, 0) |
| 7 | Northwest | (−1, −1) |

[Walk](previas/andar.gif) · [Run](previas/correr.gif) · [Dash](previas/dash.gif) · [Movement demo](locomocao/README.md) · [Original artwork](origem/) · [Roxy's animation sheets](arena/arte/atiradora/movimento.txt)

## Earlier versions

Older prototypes, footage and reports use the original Portuguese working names and earlier combat rules.

- **0.15.1** · [Daigo’s glowing katana and saved dash](previas/Daigo-Katana.png)
- **0.15.0** · [Daigo's three-hit combo](previas/Daigo-Combo.mp4)
- **0.14.0** · [Independent cameras and pursuit](previas/Open-Sectors.mp4) · [Open floor tests](campanha/v0.14.0/README.md)
- **0.13.0** · [Live grates](previas/Live-Grates.mp4) · [Five-floor route](campanha/v0.13.0/README.md)
- **0.12.0** · [Black Box and four team combos](previas/Black-Box.mp4) · [Balance tests](campanha/v0.12.0/README.md)
- **0.11.1** · [Reactor and finale](previas/Briggs-0.11.1.mp4) · [1,080 simulated boss fights](campanha/v0.11.1/README.md)
- **0.8.0** · [Balance Lab preview](previas/Balance-Lab.mp4) · [Settings](previas/Balance-Lab.png)
- **0.7.0** · [Title and combat preview](previas/Crowler.mp4) · [Campaign tests](campanha/v0.7.0/README.md)
- **0.6.0** · [Heavy attack and guard break](previas/Combo.mp4) · [Campaign tests](campanha/v0.6.0/README.md)
- **0.5.0** · [Tower footage](previas/Torre.mp4) · [Enemy lineup](previas/Rivais.png) · [Campaign tests](campanha/README.md)
- **0.4.0** · [Two-player duel](previas/Dupla.mp4) · [Arena tests](balanco/README.md)
