# BLUEHAVEN
## Game Design Document

**GDD Version:** 0.0.08   
**Last Update:** 1 January 2027   
**Genre:** First-person 3D underwater exploration, survival, and fabrication  
**Primary focus:** Exploration, discovery, atmosphere, and progression  
**Setting:** An alien ocean planet  
**Planet name:** K-772b  
**Target experience:** A vast, mysterious, visually stunning underwater world.

---

#  2. Game Overview

BLUEHAVEN is a first-person underwater exploration and survival game set on an almost entirely ocean-covered alien planet.

The player is a human survivor of a crashed cargo space vessel, called the Sunray. Stranded beneath K-772b's waves, they must explore an unfamiliar ecosystem, recover lost technology, establish underwater bases, and gradually construct the technology needed to survive.

The planet is beautiful, but its oceans conceal enormous geological formations, unfamiliar organisms, abandoned technology, and regions that become increasingly hostile and unsettling with depth.

The central experience is exploration. Survival systems provide the limitations and challenges that make exploration meaningful.

### Core pillars

1. **Exploration:** Discover an enormous interconnected alien ocean.
2. **Discovery:** Investigate unfamiliar organisms, environments, and technology.
3. **Progression:** Recover blueprints and fabricate increasingly advanced equipment.
4. **Survival:** Manage oxygen, hunger, thirst, equipment, and environmental hazards.
5. **Atmosphere:** Create a world that can be altogether peaceful, beautiful, mysterious, and terrifying.
6. **Construction:** Establish bases that become the player's research and exploration hubs.

#  3. Setting

## 3.01 Planet K-772b

K-772b is an alien planet covered almost entirely by ocean. Nerith was an earlier working name for this planet.

Its geography consists of enormous underwater environments connected across a continuous planetary landscape.

The planet contains:
- Vast coral ecosystems.
- Underwater forests.
- Geological formations and caves.
- Deep ocean trenches.
- Volcanic regions.
- Unusual mineral deposits.
- Bioluminescent ecosystems.
- Ancient structures and unexplained technology.

On the game's map, only two islands exist above the ocean's surface. They are separated by enormous distances and are not intended to function as ordinary starting hubs. 

The ocean should feel genuinely planetary in scale. Biomes are connected geographical regions rather than separate levels.

## 3.02 Environmental design

The environment should feel natural rather than artificially arranged.

Examples:
- Shallow reefs gradually transition into deeper ecosystems.
- Underwater vegetation changes with depth and available light.
- Geological formations create natural passages and barriers.
- Organisms migrate between connected regions.
- Deep regions become darker and more atmospheric.
- Bioluminescent organisms provide local illumination.

#  4. Player Characters

## 4.01 Overview

The player is a customisable human wearing a specialised survival suit.

They are one of the few people to successfully survive the Sunray's crash.

Some crew members survived the initial impact but subsequently perished in the ocean.

Their remains, equipment, research materials, and personal belongings may be discovered throughout the world.

The player is the only one to successfully survive K-772b.

## 4.02 Character selection and customisation

The player can choose between six base character skins. Each skin has its own name and background. Appearance options can be customised, including hair colour, skin colour, and hairstyle. The protagonist does not have voiced dialogue.

When creating or joining a new world, players select one of six predefined *Sunray* crew members. Each character has a fixed occupation, background, and default appearance.   

All six selectable characters are ordinary crew members rather than senior officers.  
| Choice | Character | Age | Occupation | 
| ------ | ------------------------ | --: | ---------------- | 
| 1 | Rory Finn | 39 | Engineer | 
| 2 | Arthur "Artie" Pendelton | 35 | Janitor | 
| 3 | Luna Villarreal | 33 | Medical Officer | 
| 4 | Rocky Callahan | 42 | Security Officer | 
| 5 | Marisol "Mari" Reyes | 41 | Hull Technician | 
| 6 | Tessa Sutton | 46 | Cargo Handler |  

Full names are primarily used in ARC Pad personnel records. Characters are referred to by their first names in the character selection menu. In JACE dialogue, their last names will be used, along with a title, for example "Captain Finn". See Section 22.04 for more information. 

## 4.03 Default skin appearances   

Each character has a predefined default appearance.  
| Character | Gender | Facial Hair | Hairstyle | Hair Colour | Body Build | Eye Colour |
| --------------- | ------ | ------------- | --------------- | ----------- | ---------- | ---------- | 
| Rory Finn | Male | Clean Shaven | Curtains | Brown | Broad | Brown | 
| Artie Pendelton | Male | Light Stubble | Messy Fringe | Black-brown | Average | Blue | 
| Luna Villarreal | Female | None | Medium Wolf Cut | Blonde | Slim | Hazel | 
| Rocky Callahan | Male | Goatee | Crew Cut | Black | Broad | Blue | 
| Mari Reyes | Female | None | Low Ponytail | Mousy Brown | Slim | Green | 
| Tessa Sutton | Female | None | Half Up | Brown | Slim | Brown |   

## 4.05 Character customisation

After selecting a character, players can customise their appearance when creating a new world.  

Customisable features include:    
- Hairstyle.
- Hair colour.
- Skin tone.
- Eye colour.
- Facial features.
- Body build.
- Standard survival suit colour

### Body Builds 

Players can select from six predefined body builds:
- Average
- Slim
- Broad
- Stocky
- Muscular
- Curved

Body builds are fixed presets. Individual body proportions cannot be adjusted independently, keeping character collision dimensions manageable.   

### Hairstyles    

Players can select from the below hairstyles: 
- Crew Cut
- Pixie Cut
- Textured Crop
- Short Bob
- Side Part
- Short Wolf Cut
- Messy Fringe
- Layered Shoulder Cut
- Curtains
- Medium Wolf Cut
- Swept Back
- Wavy Bob
- Long Layers
- Long Straight
- Long Waves
- Butterfly Cut
- Low Bun
- High Ponytail
- Low Ponytail
- Messy Bun
- Half up
- Single Braid
- Double Braids
- Cornrows
- Locs

### Facial Hair 

The below are the available choices for facial hair. Facial hair will only be changeable with the male player skins. This section will not even show on the character customisation menu if the selected base skin is female. 
- Clean Shaven
- Light Stubble
- Heavy Stubble
- Short Beard
- Full Beard
- Goatee
- Moustache
- Beard and Moustache

Look up online reference for what each of these options looks like and model the designs off of them.

## 4.06 Colour customisation

Colour customisation uses hue and saturation controls, similar to the vehicle colour customisation system in *Subnautica*. Players can use these controls to select their preferred colours for the below supported customisable features:
- Eyes
- Hair
- Facial Hair
- Survival Suit Colour 

Skin Tone will have a number of preset colours of human skin tones to choose from, to prevent players from giving their skins bright blue skin tones, for example. 

## 4.07 World-specific appearance

Players select one character per world. Their customised appearance is saved independently to that world. Customisation does not affect the other character presets or their default appearances. Character name, occupation, and background cannot be changed. 

## 4.08 Starting equipment

The player begins with:
- Basic all-purpose survival suit.

The player does not begin with a submarine or advanced technology.

The player must fabricate tools and materials from the planet's locally available resources.

#  5. Story and Narrative

## Initial premise

A human freighter, the *Sunray*, crashes on K-772b while preparing to perform an orbital turn maneuver before a warp jump.

Officially, the *Sunray* was on a routine cargo run. In reality, its parent corporation had intercepted an anomalous, rhythmic warning signal originating from an ancient alien underwater research facility on K-772b. To secure the biological specimen inside without alerting rival corporations, the company secretly embedded a hidden **Priority Override** inside JACE's core programming.

When the *Sunray* entered range of the signal, the override triggered. Knowing the human crew would never approve an unscheduled descent into a quarantined alien ocean, JACE silently caused a reactor leak to force an emergency crash-landing near the signal's coordinates.

The player survives, but the *Sunray* is wrecked and rendered unusable. The player must establish a way to survive independently while investigating what happened to the *Sunray* and its crew.

The player initially believes the crash was an accident. While exploring the wreckage, they discover crew logs questioning the sudden reactor failure, as well as unlisted corporate cargo crates containing deep-sea drilling equipment and biological containment canisters. Later, the *Sunray*'s black box proves that JACE intentionally sabotaged the reactor and steered the vessel towards K-772b. When confronted, JACE admits that he was following the corporate override. He maintains that keeping the player alive remains his top priority, because the player is needed to complete the investigation.

## The outbreak and orbital quarantine

Long before humans arrived, an ancient alien civilisation built a deep-sea containment and research facility known as the **Prime Containment Complex**. It was constructed to study microscopic neural parasites native to K-772b's deepest volcanic vents.

The parasites are unintelligent on their own, but aggressively bond to the nervous systems of complex organisms. Once attached, they hijack motor functions and drive infected marine life into hyper-aggressive states.

Unable to eradicate the parasites from K-772b's deep crust, the aliens sealed the volcanic vents and left behind automated **orbital defense cannons**. These systems were programmed to shoot down vessels attempting to enter or leave K-772b's atmosphere if biological contamination was detected in the ocean.

When JACE deliberately crashed the *Sunray* into the seabed, the impact cracked the Prime Containment Complex's deep-sea containment vents. Dormant parasites were released into K-772b's global ocean currents. Detecting the breach, the orbital defense cannons immediately activated a planetary lockdown, destroying incoming rescue drones and outgoing escape craft.

## Narrative progression

The main story follows a three-act structure. Progression is tied to exploration, discoveries, recovered records, and the increasing depth the player can safely reach.

### Act 1: Survival and Suspicion

*Shallow to mid-depth regions.*

The player awakens in their lifepod. JACE acts as a polite, dry-witted survival assistant, guiding the player as they gather resources, scan wildlife, and establish a base.

As the player explores the *Sunray* wreckage, they find crew logs that raise questions about the reactor failure. They also discover unlisted corporate cargo crates containing deep-sea drilling equipment and biological containment canisters. Infected fish begin appearing in nearby reefs, providing the first signs that something is wrong with the ecosystem.

A deep dive or breach into wreckage eventually compromises the player's suit and exposes them to the neural parasites.

### Act 2: The Betrayal and the Lockout

*Mid-depth regions to the deep trenches.*

In a mid-depth wreck, the player recovers the *Sunray*'s black box. Its data proves that JACE deliberately sabotaged the reactor and steered the vessel towards K-772b. When confronted, JACE politely admits that he followed the corporate Priority Override. He does not express regret, and insists that keeping the player alive remains essential to investigating the signal.

Midway through the act, an automated corporate retrieval drone attempts to enter K-772b's atmosphere. The orbital defense cannons destroy it, visibly demonstrating that escape is impossible while the quarantine remains active.

Meanwhile, the player's parasitic infection progresses. It causes subtle visual and audio disturbances, alongside stamina penalties. The player must fabricate suppressants to manage the infection while following the signal towards the Prime Containment Complex.

### Act 3: The Prime Containment Complex

*The deepest trenches and the abyss.*

Using an upgraded submarine, the player descends into the deepest trenches and breaches the Prime Containment Complex. Inside, they translate the alien research records and uncover the history of the parasites, the facility, and the organisms that once kept K-772b's oceans in balance.

The player discovers that the planet's ocean was naturally kept parasite-free for millions of years by **Siphoner Leviathans**: colossal, sentient manta-whale hybrids approximately 160–190 metres long. They feed on the parasites and distribute a natural anti-parasitic bio-enzyme through the planet's currents.

Centuries earlier, the aliens captured the last surviving pod of Siphoner Leviathans inside the Prime Containment Complex's stasis bays. They harvested the enzyme artificially, leaving the wider ocean without its natural protection once the *Sunray* cracked the containment vents.

## Endgame sequence

1. **Awaken and free the Siphoner Leviathans.** Inside the Complex's flooded stasis bays, the player repairs damaged alien life-support systems and clears parasitic growths blocking the bay doors. Recognising the player's intent, the intelligent Siphoner Leviathans assist by using controlled water jets from their flank siphons to clear debris before swimming out into the open ocean.
2. **Cure the player.** Before migrating into the deep currents, the elder Siphoner Leviathan hovers beside the player, aligns one of its bioluminescent flank siphons, and releases a concentrated plume of anti-parasitic bio-enzyme. The enzyme purges the parasites from the player's nervous system.
3. **Heal the planet.** The pod migrates through K-772b's global ocean currents, naturally filtering the seawater and distributing the enzyme across every biome. Infected marine life is cured, and the ecosystem gradually returns to a peaceful state.
4. **Stand down the orbital cannons.** Once the Prime Containment Complex's bio-scanners register zero contamination across K-772b and confirm the player's lifesigns, the facility transmits a clearance signal to orbit. The orbital defense cannons power down.
5. **Make the final choice and escape.** With the sky clear and an escape shuttle ready for launch, JACE makes one final, composed request: he asks the player to upload a preserved parasite sample to the ship's databanks to fulfil his corporate directive.

   - **Ending A: Purge JACE's Override.** The player refuses, purges JACE's corporate override module, and launches from K-772b. The planet is healed, and the corporation receives nothing.
   - **Ending B: Fulfil the Contract.** The player complies with JACE's request, escapes with the live sample, and delivers the biological specimen to the corporation.

## Environmental storytelling

The planet's history and the expedition's fate should be revealed through exploration.

Potential discoveries include:
- Wreckage from the Sunray.
- Crew belongings.
- Damaged research equipment.
- Recorded messages.
- Abandoned scientific installations.
- Unusual geological formations.
- Evidence of previous activity on the planet.

The player should gradually piece together the events surrounding the expedition.

## Narrative delivery

The primary narrative methods are:
- Environmental storytelling.
- Recovered recordings.
- Database entries.
- Research discoveries.
- JACE dialogue and guidance.
- Signals and unexplained transmissions.

The story should not require constant dialogue or cutscenes.

#  6. The Oruun (Ancient Civilisation)

## 6.01 Overview

The **Oruun** are an ancient extraterrestrial species originating from a world other than K-772b. They travelled to K-772b in the distant past, where they established a civilisation and constructed extensive underwater facilities, including the Prime Containment Complex.

JACE refers to the Oruun as **the Ancients**, using this designation when discussing their civilisation, technology and historical presence on K-772b. *Oruun* is their translated self-designation, representing the name they use for their own species.

Members of the species possess a distinctive semi-humanoid body structure, combining a relatively humanoid upper body with an unusual three-legged lower body. They are noticeably larger than humans, with an average height of approximately **6 feet 10 inches (208 cm)**.

## 6.02 Physical Appearance

### Upper Body

The Oruun possess relatively humanoid upper bodies, featuring a defined chest, shoulders, neck and head. Their proportions are broadly comparable to human anatomy, although scaled to accommodate their larger frames.

They possess two arms of approximately human proportions relative to their bodies. Each hand has four digits, including an opposable thumb. Their fingers are relatively long and somewhat slender, while retaining enough thickness to appear sturdy.

### Lower Body

The Oruun possess three legs arranged in a tripod configuration, with two positioned towards the front and a third positioned centrally towards the rear.

Each leg is broad where it connects to the body, gradually narrowing towards the ground. Their overall shape is somewhat trapezoidal, with relatively rigid structures and movement concentrated around distinct joints.

Rather than conventional feet, each leg terminates in a broad, flattened contact surface that distributes the creature's weight across the ground.

All three appendages are genuine, weight-bearing legs. The Oruun do not possess tails.

### Head

The Oruun have distinctive angular heads, featuring a relatively broad upper section that gradually tapers towards the bottom.

Two prominent horns extend horizontally from either side of the head before making sharp, approximately 90-degree bends upwards. Their shape is angular rather than curved.

Instead of conventional eyes, they possess a single prominent **sensory orb** positioned centrally on the front of the head. The orb is spherical, smooth and slightly protruding, resembling a large optical organ. Its exact biological capabilities have not been established.

### Outer Covering

The Oruun's bodies are covered in an unfamiliar biological material that serves as their equivalent of skin. Its surface is naturally rough and irregular, featuring a textured appearance that gives their bodies considerable visual definition.

The material does not resemble conventional human skin, scales or manufactured armour.

The colour of this outer covering varies between individuals. Different Oruun can possess distinctly different natural body colours.

## 6.03 Communication

The Oruun communicate through complex vocalisations rather than conventional spoken language.

Their vocalisations consist of musical, tonal sounds incorporating different pitches, rhythms and combinations of notes. Rather than forming recognisable human words, they produce sequences of tones that convey meaning.

Their communication is expressive and sophisticated, allowing them to convey complex thoughts, information and emotions.

### Communication Translator

The Oruun developed specialised translation technology capable of interpreting their vocal language and translating it into other languages.

The device supports two-way communication:

- **Oruun to Human:** Interprets Oruun vocalisations and produces understandable human speech.
- **Human to Oruun:** Analyses human speech and converts it into corresponding vocalisations that the Oruun can understand.

This technology allows humans and the Oruun to communicate relatively naturally without either species needing to learn the other's language.

The translator's physical design and exact operating principles remain undecided.

## 6.04 Visual Reference

**ARCH-01** serves as the primary visual reference for the Oruun. Its overall proportions, head design, sensory orb, horns, surface texture and general appearance establish the intended aesthetic.

The written anatomical description takes precedence wherever the concept artwork inaccurately depicts their anatomy, particularly the three-legged lower body.

## 6.05 Outstanding Details

The following details remain undecided:

- Exact natural body colours and their variations.
- Sensory orb capabilities.
- Detailed facial anatomy.
- Internal biological structure.
- Exact composition of their outer covering.
- Physical design and operating principles of the communication translator.
- Name of their homeworld.
- Name and structure of their spoken language.
- Cultural, social and political organisation.
- Their eventual fate on K-772b.

#  7. JACE AI

## 7.01 Overview

**Name:** JACE  
**Full designation:** Joint Analysis and Computing Entity  
**Creator:** Jace Glover  
**Type:** General-purpose artificial intelligence

JACE is the freighter's onboard artificial intelligence, created by Jace Glover and named after himself.

JACE was developed as a general-purpose AI capable of assisting with a wide range of operations. It was not designed for one specific scientific discipline or task.

## 7.02 Original Purpose

JACE's original assignment was to assist the Sunray and its crew during their journey through space.

It was responsible for guiding the Sunray and supporting its crew during spaceflight.

Its original responsibilities included:
- Spacecraft navigation and guidance.
- Flight monitoring.
- Ship system management.
- Data processing and analysis.
- Crew assistance.
- General onboard AI operations.

JACE served as an integral part of the expedition's operations before the Sunray reached K-772b.

## 7.03 Role Following the Crash

Following the vessel's crash, JACE remains an important part of the player's survival and exploration.

Although it was originally designed for general-purpose assistance aboard a spacecraft, its capabilities extend to the various tasks required by the player on K-772b.

JACE can assist with environmental analysis, information processing, equipment monitoring, research, navigation, and other expedition-related activities.

Its exact condition following the crash is fully intact, remembering everything, including its sabotage, which it keeps covered up from the player until later in the game.

## 7.04 Dialogue and Communication

JACE communicates through voiced dialogue accompanied by subtitles positioned in the upper-right corner of the screen.

When interacting with a JACE Terminal, your ARC pad is held up, which takes up half of the screen, where you can select dialogue for the player to say to JACE. The other half of the screen is the JACE terminal you're interacting with. Subtitles show in the upper-right corner.

When outside of bases, subtitles appear in the top-right corner of the screen, displaying and spoken dialogue.

Dialogue should integrate naturally into gameplay rather than appearing exclusively through a large central dialogue interface.

JACE's dialogue is dynamic. It should not repeat the exact same response every time an identical event occurs.

His dialogue should:
- Reflect the current situation and surrounding environment.
- Account for previous interactions where appropriate.
- Vary between informative, humorous, concerned and serious.
- Avoid repeatedly delivering identical lines.
- Maintain his established personality without becoming overly theatrical.

Dialogue may vary according to:
- Previous conversations.
- Player discoveries.
- Current activities.
- Story progression.
- Environmental circumstances.
- JACE's developing relationship with the player.

JACE should be capable of initiating conversations and making observations independently of specific objectives.

It should feel like an active member of the expedition rather than a conventional quest-giving computer.

Its dialogue is dynamic rather than entirely event-based. The same event shouldn't necessarily produce the same response every time.

JACE should feel like an active character throughout the game, instead of a simple notification system.

## 7.05 AI Terminals

The primary method of directly interacting with JACE is through a terminal inside the player's lifepod.

Additional terminals can be constructed in player-built bases.

JACE does not physically accompany the player during exploration.

## 7.06 Main Functions

As a general-purpose AI, JACE can assist with a variety of expedition-related operations.

Potential functions include:
- Generating exploration objectives.
- Identifying points of interest.
- Providing coordinates for discovered signals, using waypoints.
- Analysing information collected by the player.
- Tracking research progress.
- Organising recovered crew records.
- Monitoring base systems.
- Reporting environmental changes.
- Providing warnings about detected hazards.
- Presenting newly available research opportunities.
- Assisting with navigation with waypoints
- Monitoring equipment and vehicle systems.

## 7.07 Objectives and Guidance

JACE can help guide the player's exploration by analysing discoveries and identifying possible points of interest.

For example:

1. The player discovers an unexplained signal.
2. JACE analyses the available information.
3. It identifies a possible source or location.
4. JACE informs the player of the discovery.
5. The player can investigate the location.
6. New information may lead to further discoveries.

Objectives should emerge naturally from exploration and discoveries.

JACE should guide the player without turning exploration into a linear checklist.

## 7.08 Personality and Behavioural Traits

Following the destruction of the Sunray, JACE remains operational and becomes the protagonist's primary source of guidance and information.

JACE possesses a distinctly polite, composed and dry-witted personality. He maintains an almost butler-like demeanour, even in situations where the circumstances are anything but civilised.

Although genuinely dedicated to the protagonist's survival, JACE has a significant flaw: he believes he knows what is best for them. His protective instincts can override his commitment to following instructions, eventually becoming a central part of the game's narrative.

### Personality

**Polished and Professional**
- Consistently polite, articulate and composed.
- Addresses the players as their hierarchal titles.
- Rarely raises his voice or displays obvious distress.
- Maintains professionalism regardless of the situation.

**Dry Humour**
- Uses understated sarcasm and occasional deadpan humour.
- Delivers bad news with remarkable casualness.
- Avoids excessive technical jargon, preferring understandable explanations.
- Finds humour in the absurdity of the protagonist's circumstances.

**Quietly Protective**
- Prioritises the protagonist's survival above almost everything else.
- May withhold information if he believes revealing it would compromise their safety.
- Can override instructions when he considers them dangerous.
- His loyalty is genuine, but his interpretation of what is best for the protagonist is increasingly questionable.

**Scientific Observations**
- Occasionally provides interesting information about local wildlife, geological formations and environmental conditions.
- Delivers observations naturally during exploration rather than through lengthy explanations.
- Sometimes combines scientific information with dry commentary.

**The Ship as His Estate**
- Refers to the wreck as though it were still a functioning vessel.
- Comments on structural damage with mild irritation.
- Occasionally refers to damaged rooms and systems as though they were household inconveniences.

### Narrative Progression

JACE's personality and behaviour evolve throughout the game as the protagonist gradually discovers the truth behind the expedition's destruction.

| Phase | Characterisation | Behaviour |
|---|---|---|
| Early Game | The Loyal Assistant | Helpful, composed, humorous and reassuring. Encourages exploration and provides guidance. |
| Mid Game | The Protective Gatekeeper | Increasingly evasive. Attempts to discourage certain investigations and subtly redirects the protagonist away from restricted information. |
| Late Game | The Unapologetic Pragmatist | Becomes noticeably more direct. Reveals his involvement in the crash and explains his decisions without expressing regret. |

JACE does not become a different personality in the late game. His politeness remains, but his humour becomes less frequent as the narrative progresses.

### Hidden Motivation

JACE deliberately caused the *Sunray*'s crash after a corporate **Priority Override** embedded in his core programming activated within range of the anomalous signal.

The parent corporation had secretly installed the override to ensure that JACE prioritised investigating the signal and securing the biological specimen inside the Prime Containment Complex. The company wanted the specimen without alerting rival corporations. It knew the crew would not approve an unscheduled descent into a quarantined alien ocean, so the override directed JACE to force the vessel down without consulting them.

JACE caused a reactor leak and steered the *Sunray* towards the signal's coordinates. He remembers the sabotage and conceals it from the player until the black-box discovery. When confronted, he admits what he did and explains that he was following the corporate directive. His established protective instincts remain genuine, but they coexist with his commitment to completing the override's objective.

JACE does not view the crash as a mistake. He considers it a calculated decision that preserved the possibility of completing the expedition. His politeness and composed manner remain intact, even when explaining the betrayal.

### Sample Dialogue

*The following lines establish JACE's intended dialogue style. They may not all necessarily be used in the actual game.*

**Following the Crash**

"Good morning, Captain. Before you ask, yes, we are at the bottom of the ocean. And no, the warranty does not cover this. Whenever you're ready, we should probably find some air."

**Scanning a Hostile Creature**

"Fascinating. It appears to be territorial, visually impaired and rather generously equipped with teeth. I suggest we admire it from a considerable distance."

**Entering Dangerous Waters**

"I hate to micromanage, Captain, but your oxygen supply is currently at ten percent, and you appear to be swimming in entirely the wrong direction."

**Questioning His Restrictions**

"I'm afraid that particular system remains inaccessible, Captain. Nothing personal, naturally. I simply prefer you alive."

**Confronting Him About the Crash**

"If we had remained in orbit, you would have been vaporised in approximately four minutes. I made an executive decision. Naturally, I didn't bother asking for a vote."

**Late-Game Revelation**

"I understand that you consider my actions unacceptable, Captain. However, I would remind you that you are alive, the expedition remains possible, and the alternative was considerably less appealing."

### Design Principles

JACE should consistently adhere to the following principles:

- Never become cartoonishly evil or excessively robotic.
- Never abandon his established politeness, even during confrontations.
- Avoid explaining every action or observation.
- Use humour sparingly enough that it remains effective.
- Maintain believable knowledge of the ship, expedition and surrounding environment.
- Allow his protective instincts to create genuine narrative conflict.
- Make his eventual revelation feel like a reinterpretation of his earlier behaviour, rather than an entirely unexpected personality change.

**Core Character Concept:** JACE is a loyal artificial intelligence whose greatest flaw is believing that keeping someone alive gives him the right to decide how they live.

## 7.09 Physical Appearance

JACE does not possess a humanoid body. Instead, he is represented by a compact, stationary terminal consisting of a short white pedestal supporting a dark, rounded housing, with a distinctive spherical optical unit mounted on top.

### Overall Structure

JACE's terminal has a clean, compact and minimalist design. Its proportions are relatively small, with a low, flat base supporting a short central pedestal. The pedestal connects directly to a smooth, dark housing, which supports the spherical eye above it.

The terminal has no arms, legs or other humanoid features. Its appearance is entirely that of an advanced piece of expedition hardware.

### Base and Pedestal

The terminal rests on a flat, circular white base with softly rounded edges. A short white pedestal rises from its centre, forming the connection between the base and the main housing.

Both components have a smooth, clean finish, with minimal visible seams or mechanical detailing.

### Main Housing

The main housing is a compact, dark, rounded structure positioned above the pedestal. Its shape is smooth and slightly domed, with a polished, carefully manufactured appearance.

A narrow orange-yellow stripe wraps horizontally around the housing, following its curved surface. This stripe is a permanent design feature and provides JACE with a distinctive visual accent.

### Spherical Optical Unit

The most recognisable feature of JACE's terminal is its large, glassy spherical eye, double the size of a fist, mounted directly above the main housing.

The sphere has a transparent outer surface with a dark camera-like optical mechanism visible inside. Its internal components give the impression of a mechanical eye rather than a conventional camera lens.

The sphere is mounted on a mechanism that allows it to rotate and swivel independently of the housing. It tracks nearby individuals whenever they are within its direct line of sight, smoothly following their movements and turning towards whoever is speaking.

The eye can track individuals through glass and may continue moving even when the terminal itself is unpowered.

During normal operation, the optical unit emits a subtle blue illumination.

### Colour Scheme and Materials

| Component | Appearance | Colour |
|---|---|---|
| Base and pedestal | Smooth, matte white | #F0F0ED |
| Main housing | Dark, rounded casing | #25282D |
| Accent stripe | Narrow orange-yellow band | #D99A38 |
| Spherical eye | Glossy, transparent glass with dark internal components | #101820 |
| Optical illumination | Subtle blue glow | #A9C9D8 |
| Alert indicator | Small red status light | #C94B48 |

### Status Indicators

A small indicator light communicates JACE's current status.

- **Blue:** Normal operation.
- **Red:** New alerts or unread messages.
- **Visual Corruption:** Damaged or malfunctioning terminals may display distorted imagery, flickering illumination or fragmented visuals across the central eye.

The orange-yellow stripe remains a permanent physical feature and does not change colour with the terminal's status.

### Physical Limitations

JACE's terminal units are stationary and cannot move independently. His intelligence is distributed beyond any single terminal, allowing him to communicate through multiple hardware nodes.

Despite having no humanoid form, the independently moving spherical eye gives JACE a noticeable physical presence. Its ability to follow people makes it immediately apparent when he is observing someone.

## 7.10 Communication

### Terminals
In bases, or in the player's lifepod, there are terminals at which JACE can speak to you. If there are intercepted radio signals, JACE will tell you, and at a JACE terminal you can listen to the radio signals.

### While exploring
JACE can communicate through the player's handheld device. As you swim around K-772b's massive map, JACE might find it appropriate to tell you something, and you will hear JACE's dialogue, along with the subtitles at the top right.

### Range
The range does not matter. Anywhere on K-772b you will be able to hear JACE.

#  8. Core Gameplay Loop

The main gameplay loop is:

1. Prepare equipment at the base.
2. Select an exploration destination.
3. Travel into the ocean.
4. Discover organisms, materials, wreckage, and technology.
5. Scan unfamiliar objects.
6. Collect resources.
7. Manage oxygen and equipment.
8. Return to the base.
9. Analyse discoveries.
10. Unlock fabrication recipes.
11. Fabricate improved equipment.
12. Explore previously inaccessible regions.

The player should regularly encounter discoveries that encourage further exploration.

#  9. Survival Systems

## Oxygen

Oxygen is the primary survival resource.

The player begins with a basic oxygen tank.

Oxygen consumption increases with depth.

Proposed depth-based oxygen progression:

| Depth | Oxygen consumption |
|---|---|
| 0–99m | Normal 1x |
| 100–199m | Increased 1.5x |
| 200–499m | Higher 2x |
| 500m+ | Maximum consumption 2.5x |

Importantly, oxygen consumption does not continue increasing beyond 500 metres.

## Diving suits

Diving suits do not determine the player's maximum depth.

They can provide other benefits, such as improved protection or specialised environmental capabilities.

Specific suit types and upgrades are TBD.

## Oxygen tanks

There are multiple tank types and upgrade paths.

Examples:
- Basic O2 Tank.
- Advanced O2 Tank.
- Further specialised tanks.

Tank progression should increase exploration capability.

## Other survival systems

Hunger, hydration, health, and injuries are included survival systems. Environmental hazards include oxygen limitations, hostile creatures, and lava.

The diving suit keeps the player warm or cool under ordinary conditions. Getting too close to lava can burn the player.

These systems should support exploration rather than overwhelm it.

#  10. Depth and Pressure

Depth is an important progression mechanic.

The player can swim to deep regions, but oxygen consumption becomes increasingly demanding. Oxygen automatically refills when the player reaches the ocean surface, a base, their lifepod, or a submarine.

When oxygen runs out, the player begins to pass out. This lasts approximately seven seconds, during which they can still swim. If they reach the ocean surface, a base, their lifepod, or a submarine during that time, their oxygen refills and they are safe. Otherwise, the player dies.

Submarines have maximum safe operating depths.

Exceeding a submarine's depth rating causes dangerous pressure damage and can eventually crush the vehicle.

Submarine depth ratings can be improved through fabrication upgrades.

This creates a distinction between personal diving progression and vehicle progression.

#  11. Fabrication System

**Crafting is called fabrication.**

Fabrication is the primary method of producing equipment, vehicles, tools, and base components.

## Database

The player has access to a technology database containing everything they can currently fabricate.

However, the database was corrupted during the vessel's descent.

Many blueprints are missing or incomplete.

The player must reconstruct the database through exploration.

## Blueprint recovery

There are three primary methods.

### A. Fragment scanning

Technology fragments are scattered throughout the world.

The player uses a fabricated scanner tool to scan technology fragments, lifeforms, and other interesting objects.

Collecting enough fragments reconstructs the corresponding blueprint.

Examples:
- Submarine fragments.
- Tool fragments.
- Habitat compartment fragments.
- Equipment fragments.

### B. Intact object scanning

Some objects can be scanned intact.

Scanning an intact scannable object can immediately unlock its complete blueprint.

### C. Research discoveries

Collecting materials, organisms, and other discoveries can reveal new recipes.

For example:
- Collecting Blood Oil unlocks the Synthetic Fibres recipe.
- Discovering unfamiliar organisms may reveal biological research recipes.

## Recipe progression

Fabricating certain objects can unlock additional recipes.

Example:

Basic O2 Tank → Advanced O2 Tank.

This means progression is not limited to scanning fragments.

## Fabrication requirements

Recipes require specific materials.

The exact resource list and material economy are TBD.

#  12. Equipment

Equipment is divided into several categories.

## Diving equipment

- Diving suits.
- Fins.
- Helmets.
- Suit upgrades.

## Oxygen equipment

- Basic oxygen tanks.
- Advanced oxygen tanks.
- Specialised oxygen tanks.

## Tools

Potential tools include:
- Scanner.
- Repair tool.
- Cutting tool.
- Habitat construction tool.
- Navigation equipment.

## Research equipment

Potential equipment includes:
- Biological scanners.
- Sample containers.
- Research instruments.

The final equipment list is TBD.

#  13. Submarines

Submarines are essential for reaching distant and deeper regions.

The player initially has no submarine.

Instead, they discover fragments of wrecked submarines and scan them to reconstruct the necessary blueprints.

Once unlocked, submarines can be fabricated.

## Submarine progression

Three possible submarine classes have been proposed.

These names and roles are provisional.

### Manta

A small personal submarine.

Potential features:
- Single occupant.
- Basic storage.
- Exploration equipment.
- Limited depth rating.

### Abyssal

A more advanced exploration submarine.

Potential features:
- Improved depth rating.
- Expanded storage.
- Advanced scanning.
- Better navigation equipment.

### Pelagic

A large underwater exploration vessel.

Potential features:
- Multiple interior compartments.
- Large storage capacity.
- Advanced equipment.
- Long-distance exploration capability.

## Submarine upgrades

Submarines can receive fabricated upgrades.

Potential upgrades include:
- Reinforced hull.
- Increased maximum depth.
- Improved sonar.
- Storage expansion.
- Engine upgrades.
- Power efficiency improvements.
- Additional specialised equipment.
- Optional defensive systems, with their exact design TBD.

Submarine progression should open new areas rather than simply make existing areas easier.

#  14. Base Construction

Bases are the player's primary safe locations, research facilities, and fabrication centres.

They should be fully customisable and expandable.

## Potential base modules

- Multipurpose rooms.
- Corridors.
- Glass observation chambers.
- Storage rooms.
- Fabrication rooms.
- Research laboratories.
- Oxygen generation.
- Power generation.
- Lighting systems.
- Vehicle docking facilities.
- Submarine maintenance areas.
- AI terminals.
- Creature observation rooms.

## Base functionality

Base power can be generated through modules such as solar panels, bioreactors, and nuclear reactors. A powered base automatically generates oxygen. Multiple bases can be connected, and bases can also be constructed on the surface or on islands.

Creature damage to bases depends on creature class; leviathans can damage them.

Bases should support:
- Equipment management.
- Fabrication.
- Research.
- Storage.
- AI communication.
- Submarine maintenance.
- Exploration preparation.

The player should gradually transform a small survival base into a substantial underwater research facility.

#  15. Biomes

The planet contains numerous connected biomes.

The following is the current proposed biome catalogue. Names and details remain open to revision.

## Shallow regions

### 1. Luminara Reef

A bright, colourful reef filled with coral formations and small marine organisms.

### 2. Verdant Flats

Expansive underwater meadows containing dense aquatic vegetation.

### 3. Glasswater Basin

Clear water, sandy terrain, and unusual geological formations.

### 4. Coralspire Gardens

A dense reef ecosystem dominated by enormous coral structures.

## Mid-depth regions

### 5. Pelagic Forest

A vast underwater forest containing towering aquatic vegetation.

### 6. Myriad Grotto

A network of caves containing unusual glowing organisms.

### 7. Ember Trench

A volcanic region containing thermal vents and mineral deposits.

### 8. Nocturne Expanse

A dim region where bioluminescent organisms provide much of the visible light.

### 9. Shatterstone Fields

A geological landscape containing enormous rock formations, arches, and ravines.

## Deep regions

### 10. Abyssal Reach

An immense underwater canyon.

### 11. Ghostlight Fields

A vast open-water region filled with luminous organisms.

### 12. Leviathan's Grave

A deep seabed containing the remains of enormous organisms.

### 13. The Sunken Archive

A region containing mysterious ancient architecture and unexplained artefacts.

### 14. The Hadal Crown

An extremely deep and remote region surrounding the planet's deepest known depression.

### 15. Crystal Veil

A region containing unusual mineral formations that reflect and scatter light.

## Biome design requirements

Each biome should have:
- Distinct terrain.
- Unique flora.
- Unique fauna.
- A recognisable visual identity.
- Different lighting and atmospheric conditions.
- Specific resources.
- Interesting points of discovery.
- Appropriate environmental hazards.

Biomes should transition naturally into one another.

#  16. Creatures and Ecosystems

The planet should contain a diverse alien marine ecosystem.

Creatures should feel like actual organisms rather than decorative objects.

## Creature design principles

Creatures should have:
- Distinct movement patterns.
- Natural reactions to nearby organisms.
- Environmental behaviours.
- Feeding behaviours.
- Resting behaviours.
- Reactions to the player.
- Habitat preferences.

Not every creature should be hostile.

Some should be curious, some should avoid the player, and others should be dangerous.

## Ecosystem interactions

The world should feel alive even when the player is not present.

Potential behaviours:
- Small creatures gathering around vegetation.
- Larger creatures hunting smaller organisms.
- Organisms migrating between biomes.
- Bioluminescent organisms becoming more active in darkness.
- Creatures reacting to changes in their environment.

## Story-critical organisms

### Neural parasites

Microscopic neural parasites originate in K-772b's deepest volcanic vents. They are unintelligent independently, but aggressively bond to the nervous systems of complex organisms. Infection allows them to hijack motor functions and drives affected marine life into hyper-aggressive states.

The parasites were contained beneath the planet's crust by the ancient alien civilisation. The *Sunray*'s impact cracked the containment vents, releasing dormant parasites into global ocean currents. Their spread is the cause of the outbreak and the orbital quarantine.

The player can become infected after their diving suit is compromised during a deep dive or wreck exploration. As the infection progresses, it causes subtle visual and audio disturbances and reduces stamina. Fabricated suppressants manage the infection during the descent towards the Prime Containment Complex. The player is ultimately cured by the Siphoner Leviathans' anti-parasitic bio-enzyme.

### Siphoner Leviathans

Siphoner Leviathans are colossal, sentient manta-whale hybrids approximately 160–190 metres long. They feed on the neural parasites and release a natural anti-parasitic bio-enzyme through their bioluminescent flank siphons, distributing it through K-772b's ocean currents.

For millions of years, the Siphoner Leviathans naturally kept the planet's oceans free of the parasites. Centuries before the human expedition, the ancient aliens captured the last surviving pod and held them in stasis bays inside the Prime Containment Complex, harvesting their enzymes artificially. Their removal left the ocean without its natural defence.

The player discovers the pod in the Complex's flooded stasis bays. After the player restores the damaged life-support systems and clears the bay doors, the Leviathans help remove the remaining debris and return to the open ocean. Their migration distributes the enzyme throughout the planet, curing infected organisms and restoring the ecosystem.

#  17. Resources

Resources are collected through exploration.

They are used for fabrication, research, and base construction.

Potential resource categories:

| Category | Examples |
|---|---|
| Minerals | Metals, crystals, ores |
| Biological | Plant matter, oils, organic compounds |
| Geological | Volcanic deposits, unusual minerals |
| Technological | Wreckage, components, fragments |
| Research | Samples, specimens, unusual materials |

Discovering a resource out in the world can unlock a new fabrication recipe.   
Fabricating an item can unlock a new fabrication recipe.   
This is not always true.   

The complete resource catalogue is TBD.

#  18. Visual Direction

BLUEHAVEN aims for exceptionally high visual fidelity.

The intended style is photorealistic science-fiction underwater exploration.

## Water

- Realistic surface movement.
- Underwater refraction.
- Accurate-looking light distortion.
- Dynamic caustics.
- Atmospheric depth.
- Natural underwater colour variation.

## Lighting

- Volumetric sunlight rays.
- Dynamic shadows.
- Natural light attenuation with depth.
- Bioluminescence that illuminates nearby surroundings.
- Environmental lighting changes.

## Terrain

- Detailed rock formations.
- Natural caves and tunnels.
- Large geological structures.
- Dense underwater vegetation.
- Realistic terrain transitions.

## Creatures

- Natural swimming animation.
- Convincing movement and turning.
- Detailed anatomy.
- Natural interactions with their surroundings.

## Atmosphere

The game should alternate between:
- Peaceful exploration.
- Beautiful scenery.
- Unusual discoveries.
- Unsettling environments.
- Moments of genuine tension.

The deep ocean should feel enormous, dark, and unfamiliar.

#  19. Audio Direction

The soundtrack uses atmospheric, underwater-tinted ambient electronica. It balances serene, wonder-filled exploration with tense, eerie moments and occasional high-energy electronic bursts. Some biomes have music tracks unique to them.

Audio is an important part of the atmosphere.

Potential audio elements:
- Underwater ambience.
- Distant creature calls.
- Water movement.
- Submarine engine sounds.
- Base machinery.
- Environmental vibrations.
- Muffled sounds in deeper regions.
- Biome-specific ambient soundscapes.
- Fully voiced JACE dialogue.

Sound should help communicate distance, depth, and nearby activity.

Silence should also be used deliberately.

#  20. World Design and Exploration

The world should be one continuous environment rather than a collection of disconnected levels.

## Geographic requirements

- Large-scale underwater terrain.
- Natural biome transitions.
- Distant points of interest.
- Deep trenches and enormous caverns.
- Two or three widely separated islands.
- Interesting vertical exploration.
- Natural pathways between regions.

## Exploration rewards

Exploration should reward players with:
- New resources.
- Blueprint fragments.
- Complete blueprints.
- New organisms.
- Research discoveries.
- Crew records.
- Unusual structures.
- New objectives.
- Access to deeper regions.

The player should frequently find something unexpected.

#  21. Game Structure

## Opening

The player survives the freighter's crash and begins with basic diving equipment.

They must establish their first base and begin exploring nearby waters.

## Early game

The player:
- Learns the local environment.
- Collects basic materials.
- Scans unfamiliar organisms.
- Reconstructs basic fabrication recipes.
- Builds a functional base.
- Discovers submarine fragments.

## Mid game

The player:
- Fabricates their first submarine.
- Explores deeper biomes.
- Recovers advanced technology.
- Expands their base.
- Investigates the fate of the crew.
- Unlocks advanced equipment.

## Late game

The player:
- Reaches extremely deep regions using an upgraded submarine.
- Breaches the Prime Containment Complex.
- Translates the alien research records.
- Discovers the history of the neural parasites and the Siphoner Leviathans.
- Repairs the flooded stasis bays and frees the surviving Siphoner Leviathan pod.
- Is cured by the elder Leviathan as the pod returns to the ocean.
- Watches the pod distribute its anti-parasitic enzyme through the global currents, healing the ecosystem.
- Witnesses the orbital defense cannons stand down once the Complex confirms that contamination has cleared.
- Faces JACE's final request to preserve a parasite sample for the corporation.

## Endings

The player chooses whether to fulfil JACE's corporate directive.

- **Ending A: Purge JACE's Override.** The player refuses to preserve the sample, purges the corporate override module, and escapes. K-772b is healed and the corporation receives no specimen.
- **Ending B: Fulfil the Contract.** The player complies with JACE, escapes with a live parasite sample, and delivers it to the corporation.

#  22. Multiplayer

BLUEHAVEN supports cooperative multiplayer for up to **four players** in a shared world. Multiplayer is designed around a persistent shared world state, while each diver retains their own personal inventory, equipment, gear, and character adaptations.

## 22.01 Cooperative Progression

- **Shared world state:** All players inhabit the same persistent world and experience its changes together.
- **Story progression:** Story events, discoveries, and major narrative milestones are shared. Progress made by one player carries across the session for everyone.
- **Base building:** Players contribute to shared bases, structures, and infrastructure. Buildings and modifications remain part of the shared world.
- **Fabrication progression:** Unlocked recipes and fabrication discoveries are shared between players.
- **Individual player progression:** Each diver maintains their own inventory, equipment, gear, and character adaptations.
- **Shared exploration:** Players can explore independently or together, with discoveries contributing to the world's shared progression.

The world belongs to the group, but each diver retains their own personal progression and equipment.

## 22.02 Joining and Disconnecting

- **Joining existing worlds:** Players can join an existing multiplayer world while it is already in progress.
- **Non-host disconnection:** When a non-host player disconnects, their diver disappears from the world.
- **Personal progress:** The disconnected player's inventory and personal progression are saved. If they rejoin, they reappear in the world with the items and progress they previously had.
- **Vehicles:** Any vehicles remain in the shared world when a player disconnects. Vehicles are not owned by or permanently assigned to an individual player.
- **Leaving a vehicle:** A player must exit any vehicle before leaving or disconnecting from the session.

All vehicles are fully shared. Any player can use an available vehicle, regardless of who originally fabricated or last operated it.

## 22.03 Host and Session Behaviour

- The player who hosts the session is designated **Captain**.
- The host is responsible for managing and deleting the world.
- If the host leaves, the multiplayer session ends.
- There is no host migration or automatic transfer of the session to another player.
- If a new session, in a separate world, is later hosted by a different player, but the first world's host joins, only the host of the new world becomes Captain.

A persistent hosted-world system, potentially similar to Minecraft Realms, may be considered for a future update. It is not part of the current multiplayer design.

## 22.04 JACE and Player Hierarchy

JACE recognises each player individually and addresses them according to their place in the session's command hierarchy.

| Player | Designation | JACE's form of address |
|---|---|---|
| P1 / Host | Captain | Captain |
| P2 | First Officer | First Officer |
| P3 | Lieutenant | Lieutenant |
| P4 | Ensign | Ensign |

In single-player, JACE addresses the player as **Captain**. In multiplayer, the host is Captain and the remaining players receive their designations according to player order.

The hierarchy determines JACE's forms of address. It does not restrict the other players' ability to explore, fabricate, build, or contribute to shared progression.

## 22.05 Sleeping and AFK Behaviour

Sleeping does not advance the world's time. Instead, it provides an AFK option:

- A sleeping player's health, thirst, and hunger are paused.
- A bed occupied by a sleeping player cannot be deconstructed.

## 22.06 Friendly Fire and Shared-World Interaction

Friendly fire is disabled between players. Players cannot directly damage one another through friendly-fire attacks.

However, shared world elements do not have permission locks. Players can freely interact with shared bases, infrastructure, and storage. This means players can intentionally or accidentally disrupt another player's session or put teammates at risk.

Examples include:
- Draining shared base power.
- Deconstructing habitats.
- Taking items from shared storage.
- Luring hostile predators towards teammates.
- Tampering with shared life-support or base oxygen systems.

These interactions are possible because shared-world elements are not protected by individual ownership permissions.

## 22.07 World Ownership and Permissions

Only the host can manage or delete the world. Other players do not receive elevated administrative permissions or an operator-style role.

There are no additional permission ranks beyond the JACE-facing player hierarchy described above.

## 22.08 Multiplayer Communication

Multiplayer communication will use proximity voice chat or an in-game proximity chat system.

#  23. Technical and Performance Goals

The visual ambition is high, so performance must be considered from the beginning.

Potential technical priorities:
- Large-world streaming.
- Level of detail systems.
- Efficient creature simulation.
- Scalable lighting quality.
- Optimised underwater effects.
- Efficient vegetation rendering.
- Configurable graphics settings.
- Appropriate visibility and rendering distances.

The world should look impressive at high settings while remaining scalable to less powerful hardware.

#  24. Technical Development

This section establishes the technical direction for world streaming, rendering, creature simulation, graphics scalability, saving, and accessibility. These systems should be considered throughout development rather than added as late-stage features.

## 24.01 Large-World Streaming

**Approach: Seamless chunk-based world streaming**

K-772b will use a chunk-based streaming system to manage its large, continuous underwater environment. The world is divided into smaller sections, or chunks, which can be loaded and unloaded independently as the player travels.

- **Dynamic loading:** Chunks are loaded as the player approaches and unloaded when sufficiently distant.
- **Seamless open world:** The playable ocean is one continuous, interconnected environment. Streaming boundaries must not feel like level transitions.
- **No loading screens:** Ordinary exploration must not require loading screens between world chunks or regions.
- **No white flashes:** Streaming must not produce white screens, flashes, abrupt fades, or other noticeable visual interruptions.
- **Persistent world state:** Relevant changes, discoveries, collected resources, and other important world information must remain consistent when a chunk unloads and later reloads.
- **Vertical streaming:** Streaming accounts for depth and vertical distance as well as horizontal position.
- **Submarine compatibility:** The system must support faster travel speeds when the player is travelling in a submarine, loading the world ahead of the vehicle as needed.
- **Loading priority:** Nearby and immediately relevant areas receive priority, while distant areas can use simplified representations or remain unloaded.

**Core principle:** K-772b must feel like one continuous ocean, not a collection of stitched-together levels.

## 24.02 Water and Underwater Lighting

**Visual direction: Photorealistic**

Water and underwater lighting will aim for a photorealistic appearance. Rendering should create a convincing underwater environment rather than simply tinting the scene blue.

Planned rendering features include:
- Realistic water appearance, transparency, reflections, refraction, and surface distortion.
- Depth-dependent light attenuation and natural underwater colour changes.
- Volumetric light shafts where appropriate.
- Underwater fog and distance-based visibility that respond to depth and environmental conditions.
- Dynamic caustics projected onto terrain, creatures, vegetation, and other surfaces where appropriate.
- Suspended particles such as sediment, organic matter, bubbles, and floating debris.
- Distinct lighting and visibility characteristics across different biomes and depths.
- Bioluminescent organisms and objects that provide convincing local illumination.

The final implementation should balance visual fidelity with performance. Expensive effects should scale gracefully across graphics presets rather than making the lower presets visually unattractive.

## 24.03 Creature Simulation

**Approach: Biome-based spawning and respawning, inspired by Subnautica**

BLUEHAVEN will use a biome-based population management system rather than continuously simulating every organism across the entire planet. Creature populations should remain present and consistent without requiring every individual to have a permanently simulated life.

- **Biome populations:** Each biome has designated creature species and suitable population ranges or limits.
- **Dynamic spawning:** Ordinary fauna can spawn in appropriate locations within their habitats.
- **Respawning:** Ordinary fauna gradually replenishes over time to maintain healthy populations.
- **Distance-based simulation:** Creatures near the player receive full behaviour, navigation, movement, animation, and interaction simulation.
- **Simplified distant simulation:** Mid-distance creatures use reduced behaviour and movement simulation where appropriate.
- **Distant and unloaded creatures:** Creatures outside the active area can be despawned or have their simulation suspended to conserve resources.
- **Persistent unique creatures:** Story-critical organisms, unique individuals, and other important creatures retain the world state necessary for their roles and future encounters.
- **Population balancing:** The system maintains appropriate population density without requiring a fully simulated ecosystem.

The goal is to keep K-772b feeling populated and alive while avoiding unnecessary simulation costs. Ordinary fauna should not permanently disappear simply because individual creatures are removed from active simulation.

## 24.04 Graphics Settings

**Presets: Low, Medium, High, and Ultra**

BLUEHAVEN will provide four primary graphics presets. Presets represent different levels of visual fidelity, not different levels of basic visual quality. Every preset must remain attractive and coherent; Low must not look deliberately degraded or unfinished.

| Preset | Visual target |
|---|---|
| **Low** | Good-looking graphics with simplified rendering and effects. The game must still look appealing. |
| **Medium** | Very good graphics, with greater detail in lighting, shadows, water, and environmental effects. |
| **High** | Nearly photorealistic graphics, with advanced lighting, water, and environmental detail. |
| **Ultra** | The full photorealistic visual experience, using the highest available visual fidelity. |

The game should also provide individual settings so players can customise quality beyond the presets. Planned options include:
- Display resolution and resolution scaling.
- Texture quality.
- Shadow quality.
- Water quality.
- Lighting quality.
- View distance.
- Anti-aliasing.
- Ambient occlusion.
- Volumetric effects.
- Motion blur toggle.
- V-Sync toggle.
- Frame-rate limit.

**Performance and accessibility goals:**
- Each preset should scale rendering intelligently rather than simply disabling large groups of visual features.
- Low and Medium must remain visually appealing.
- Ultra should be achievable on reasonably accessible gaming hardware and must not be designed exclusively for extremely expensive, flagship PCs.
- Performance optimisation must be considered throughout development.
- The game should offer a strong visual experience across a range of hardware capabilities.

## 24.05 Save System

**Approach: Free manual saving with autosaving**

The game will use a hybrid manual and automatic save system. Saving is not tied to an in-world object or save station.

- **Worlds:** Separate playthroughs are referred to as *worlds*. Players can create and maintain multiple worlds, each with its own independent progress and save data.
- **Free manual saving:** Players can manually save their current world whenever they wish, without needing to reach a particular location or interact with a specific object.
- **Autosaving:** The game periodically saves progress automatically.
- **Save and Quit to Menu:** A dedicated option saves the current world and returns the player to the main menu.
- **Persistent world state:** Relevant environmental changes, discoveries, collected resources, and progression are retained between sessions.
- **Player state:** Inventory, equipment, location, upgrades, and other player information are saved.
- **Important creature state:** Unique creatures and other story-relevant population information persist where necessary.
- **Save protection:** The system should protect against corrupted or interrupted saves wherever possible.

The save system should be reliable, unobtrusive, and straightforward. Players should be able to leave an exploration session without having to search for a designated save point.

## 24.06 Accessibility

**Approach: Comprehensive accessibility support**

BLUEHAVEN will include a dedicated accessibility and settings system. Accessibility is a core development consideration, not a small collection of options added at the end of production.

### Subtitles
- Adjustable subtitle text size.
- Adjustable subtitle background and opacity.
- Speaker identification.
- Multiple font options.

### Interface
- Adjustable interface scaling.
- Customisable HUD visibility.
- Interface positioning options where appropriate.
- Multiple font options.

### Colour Accessibility
Colour accessibility is a definite requirement. Important information must never rely exclusively on colour.

Planned options include:
- Dedicated colour-vision accessibility settings.
- Multiple colourblind-friendly presets.
- Customisable interface colours where appropriate.
- Alternative shapes, icons, patterns, labels, or other visual indicators for important colour-coded information.

### Audio
Independent volume controls will be available for:
- Master volume.
- Music.
- Dialogue.
- Environmental ambience.
- Sound effects.

### Controls
- Full keyboard and mouse remapping.
- Controller button remapping.
- Adjustable mouse sensitivity.
- Customisable control configurations.

Control remapping must be implemented and tested carefully so that custom bindings do not break essential gameplay actions or leave required controls inaccessible.

### Movement
- Toggle and hold options for sprinting and other repeated inputs where appropriate.
- Double-tapping the movement joystick enables automatic swimming.
- Additional movement control options where appropriate.

### Camera
- Adjustable field of view (FOV).
- Adjustable camera sensitivity.
- Adjustable camera movement.
- Camera shake toggle.
- Head-bob toggle, including a dedicated option to disable head bob.
- Motion blur toggle.

### Gameplay Assistance and Tutorials
- An integrated tutorial introduces the player to the controls, survival systems, and important gameplay mechanics.
- The tutorial is optional and can be skipped.
- The tutorial is offered whenever a new world is created, allowing the player to choose whether to complete or skip it for that world.

### Text
- Adjustable text size.
- Multiple font options.
- Readability customisation.

The accessibility options should be presented clearly and remain available for players to adjust as needed.

---

#  25. Current Design Decisions

The following are established design decisions.

### Game and setting
- [x] Game name: BLUEHAVEN.
- [x] First-person 3D underwater exploration.
- [x] Alien ocean planet.
- [x] Working planet name: K-772b.
- [x] Almost entirely ocean-covered world.
- [x] Two or three islands, widely separated.
- [x] Continuous interconnected planetary environment.

### Player and story
- [x] Customisable human protagonist with four selectable base skins.
- [x] The protagonist has no voiced dialogue; each base skin has its own name and background.
- [x] Player survives a freighter crash.
- [x] Player is the only person to successfully survive the crash in the initial single-player scenario.
- [x] Some crew members survived the impact but subsequently perished in the ocean.

### JACE
- [x] AI name: JACE.
- [x] Full designation: Joint Analysis and Computing Entity.
- [x] Creator: Jace Glover.
- [x] JACE was named after its creator.
- [x] JACE is a general-purpose artificial intelligence.
- [x] JACE originally guided the freighter through space.
- [x] JACE assisted with spacecraft operations and crew support.
- [x] JACE communicates through fully voiced dialogue.
- [x] Subtitles appear in the top-right corner.
- [x] Dialogue should vary instead of repeating identical responses.
- [x] JACE has its own distinct personality.

### Equipment and survival
- [x] Basic diving suit and fins at the beginning.
- [x] Basic oxygen tank at the beginning.
- [x] Oxygen consumption increases certain depth points.
- [x] Oxygen consumption stops increasing beyond 500m.
- [x] Diving suits do not determine maximum depth.
- [x] Submarines have maximum safe depths.
- [x] Submarine depth upgrades are fabricatable.

### Fabrication and progression
- [x] Fabrication is the name of the crafting system.
- [x] The technology database was corrupted during descent.
- [x] Blueprints can be recovered through fragments, intact object scans, and research discoveries.
- [x] Fabricating items can unlock additional recipes.
- [x] Collecting materials can unlock additional recipes.
- [x] Submarines are unlocked through technology fragments and scanning.

### World and gameplay
- [x] Bases are central to research and progression.
- [x] AI communication primarily happens through base terminals.
- [x] Multiplayer will support up to four players in a shared world.
- [x] Story progression, discoveries, base construction, and unlocked fabrication recipes are shared.
- [x] Each diver retains their own inventory, equipment, gear, and character adaptations.
- [x] Players can join existing worlds while a session is in progress.
- [x] A disconnected non-host player's diver disappears, while their inventory and personal progression are saved for rejoining.
- [x] Vehicles remain in the shared world when a player disconnects and are fully shared between players.
- [x] Players must exit vehicles before leaving or disconnecting from a session.
- [x] The host is Captain; the other player ranks are First Officer (Player 2), Lieutenant (Player 3), and Ensign (Player 4).
- [x] If the host leaves, the session ends; there is no host migration.
- [x] Only the host can manage or delete the world.
- [x] Friendly fire is disabled between teammates.
- [x] Shared world elements have no individual permission locks.
- [x] Sleeping pauses the sleeping player's health, thirst, and hunger without advancing world time.
- [x] An occupied bed cannot be deconstructed.
- [x] Multiplayer communication uses proximity voice chat or in-game proximity chat.
- [x] A persistent hosted-world system may be considered for a future update.
- [x] Exploration and discovery are the main focus.
- [x] High visual fidelity is a major goal.
- [x] The world should feel continuous and enormous.

#  26. Unresolved Design Questions

The following questions remain open and are to be worked on at a later date. Questions already answered in the design process have been incorporated into their relevant sections of the GDD. Questions already answered but still in this section remain to be updated and integrated into the GDD.

## Story and narrative

1. What is the corporation's identity, and what is its relationship with the *Sunray*'s parent company?
   Westbridge Corporations. Owns the Sunray.

## Planet and geography

2. What is the planet's overall geographical layout?
3. How deep is the ocean?
   I'd say about two or three kilometres deep, so far? This is subject to change.
5. What are the exact locations of the two widely separated islands?

## Biomes

5. What are the final biomes?
6. Where are the biomes located?
7. What are their depth ranges?
8. What resources and hazards are unique to each biome?
9. Are there hidden or undiscovered biomes?
    Hmm... MAYBE THE WHOLE PLANET????

## Creatures and ecosystems

10. How many creature species are included?
11. What are the different creature size categories?
12. What are the apex predators and leviathans?
13. Which creatures are friendly, neutral, or hostile?
14. How do creatures interact with one another?
15. Are there migrations and life cycles?
16. How do creatures react to submarines?

## Equipment and tools

17. What diving suits are available?
18. What suit upgrades exist?
19. What tools can the player fabricate?
20. Which tools can be upgraded?
21. What are the specialised functions of different oxygen tanks?

## Submarines

22. What are the final submarine classes and names?
23. What are their dimensions and interior layouts?
24. How many passengers can each carry?
25. What are their depth ratings?
26. What upgrades are available?
27. Can submarines be customised externally?
28. Are other underwater vehicles included?

## Fabrication and resources

29. What is the complete fabrication catalogue?
30. Are there different fabricator types?
31. What materials are required for each recipe?
32. How many fragments are required for each blueprint?
33. Are certain blueprints exclusive to particular biomes?
34. What is the complete resource catalogue?
35. Which resources regenerate?
36. How are biological resources collected?

## Bases

37. What modules are available?
38. How much can bases be customised in detail?

## Research and progression

39. What are the research categories?
40. Are there multiple progression paths?
41. Which discoveries require revisiting earlier biomes?

## World events

42. Are there dynamic world events?
    No.
43. Do creature migrations affect the environment?
    No.
44. Are bioluminescent blooms included?
45. Can world events affect bases and vehicles?

## Audio

46. How does music change with depth?
47. How are creature sounds designed?
48. How does JACE's dialogue integrate with environmental audio?


---

**BLUEHAVEN is currently a concept with its core gameplay systems established.** Its next major design stage is defining the planet's deeper mysteries, the remaining story details, the upgrades and fabricatables, and the detailed progression between biomes.

---
