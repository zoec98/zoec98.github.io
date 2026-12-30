---
title: "Meeting Madame"
weight: 157
bookCollapseSection: false
date: 2026-12-30T00:00:00Z
description: |
  Storycodes: F/f, con, romance, bdsm, D/s, first-time, coming-out, poly, corset, gloves, rope, bondage, latex,
  safeword, aftercare, slow-burn, humor, hurt-comfort, past-eating-disorder

  Zoé can fix everything at CERN, except Zoé. Then an architect takes a look at her data.

  It is the hottest summer in years, and Zoé keeps CERN's computers alive.
  She lives under a roof without insulation, sleeps four hours a night, forgets to eat, and makes terrible puns about it.
  Then the roof is going to be renovated, and Diane, the architect, asks for her sensor data.
  Diane sees what is wrong with the roof. She also sees what is wrong with the tenant.

  Zoé finds out that she likes women, and that her head goes quiet when Diane tells her what to do.
  Diane explains to her what that is, and asks her if she wants it.
  And there is Aoife, who runs Diane's office, and thinks that somebody should feed her.

  This one is warm, funny and very con.
  It is about learning to say no, so that the yes is worth something.

---

{{% details title="**Storycodes**" open=true %}}
F/f, con, romance, bdsm, D/s, first-time, coming-out, poly, corset, gloves, rope, bondage, latex,
safeword, aftercare, slow-burn, humor, hurt-comfort, past-eating-disorder
{{% /details %}}

{{% details title="**Zoé can fix everything at CERN, except Zoé. Then an architect takes a look at her data.**" %}}

It is the hottest summer in years, and Zoé keeps CERN's computers alive.
She lives under a roof without insulation, sleeps four hours a night, forgets to eat, and makes terrible puns about it.
Then the roof is going to be renovated, and Diane, the architect, asks for her sensor data.
Diane sees what is wrong with the roof. She also sees what is wrong with the tenant.

Zoé finds out that she likes women, and that her head goes quiet when Diane tells her what to do.
Diane explains to her what that is, and asks her if she wants it.
And there is Aoife, who runs Diane's office, and thinks that somebody should feed her.

This one is warm, funny and very con.
It is about learning to say no, so that the yes is worth something.

{{% /details %}}

# EPUB

Read below, or [download the EPUB](meeting-madame.epub).

# Chapter 1: Heat

"It isn't the node," Zoé said. "The node is only how it starts."

She turned her laptop around so that the others could see the graph. It was a good graph. She had made it at two in the morning, when it was too hot to sleep, and it showed the storage service falling over four times in one week. Every time, it looked the same. A small dip, a pause, and then a wall.

"One machine hiccups. That's fine, machines do that. But every client that was talking to it notices at the same moment, and every one of them tries again at the same moment. That's thousands of them. So the next machine goes down, and then they all try again." She pointed at the wall. "We're not having outages. We're trampling ourselves."

There were eleven people in the meeting room and one fan. It was ten past nine, and the blinds were already down against the sun. Outside, the Meyrin site was baking. The LHC had been running again for a week, after more than three years, and everyone in the room had slept badly for one reason or another.

Zoé had slept four hours. Breakfast had been a coffee.

"So we make them wait," she said. "Each client waits a little before it tries again, and each one waits a different time. Random. And the service has to learn to say no early, before it's drowning, and not when it's already—"

"That's not really how we do things here," said Thierry Pasquier.

He said it kindly. He was a big man with a big voice and twenty years at CERN, and he had leaned back in his chair so that it creaked.

"I know," Zoé said. "That's why it keeps falling over."

Somebody laughed. Pasquier smiled as well, but not at her.

"The clients should retry quickly. That's the point of a retry. If we slow them down, the physicists will be at my door within the hour." He spread his hands. "You're still new, Zoé. You'll see."

She had been there for two years. Most of that time she had been a voice on a video call and a name under a closed ticket, working from her old bedroom at her parents' house. Perhaps that did not count.

She looked at Henrik Lund. Henrik knew more about the storage service than everyone else in the building together. If Henrik nodded, it would happen. Henrik was looking at his own screen, and his lips were moving slightly, as if he were reading.

She looked at the man next to him instead. He was looking at her T-shirt. It said *I identify as a problem* in white letters across the front, but he did not seem to have got as far as the words.

*Shoulders,* she thought, and sat up. That made it worse. She folded her arms.

"The numbers are in the ticket," she said. "If anyone wants to look."

"Great," said Pasquier. "Thanks, Zoé. So. What else do we have?"

What they had was the cooling in the west hall, and somebody's holiday, and a cable. Zoé drew little trampling feet in the margin of her notebook. She had got as far as a whole herd when she heard Pasquier's voice change. It got lower and slower. It was the voice he used when he was having an idea.

"You know, on the storage thing. What if we looked at some kind of backoff? On the client side. So that they don't all come in at once."

There was a thoughtful silence. Then people began to nod.

"That could work," somebody said.

"It would take the pressure off."

"Worth a try, Thierry."

Zoé put down her pen. He had left out the random part. Without the random part they would all wait politely for the same three seconds and *then* trample everything. He had taken her bicycle and forgotten the front wheel.

"I believe," said Claire Morel from the head of the table, "that Zoé just said that."

She said it dryly, without raising her voice. Claire was the group leader. She had been a physicist once, and she still looked at people over her black-rimmed glasses as if they were a result that she would like to see confirmed.

It went quiet. Pasquier turned to Zoé with a surprised, generous face. "Did you? Then we agree! Even better."

Everyone looked at her now. This would have been the moment to talk about the front wheel. Zoé could feel the sentence, whole and ready, and she could feel how it would sound. Petty. Shrill. Difficult.

"It's the shirt," she said. "People only read the last word."

They laughed, all of them, relieved. The meeting moved on. On the whiteboard, someone wrote *client backoff* and, behind it, *Thierry*.

She had always been good at that, at letting the air out of a room before it could burst. She hated it every single time.

* * *

By the time Zoé looked up again, the canteen had closed.

She had not meant to skip lunch. She had only wanted to read one ticket before she went, because it had been in the queue for five weeks and she felt sorry for it. Three people had worked on it. One of them had written *cannot reproduce*, one had written *probably the network*, and the third had simply assigned it to "Last Level", which was not a team. It was Zoé.

It was a pretty little problem. Now and then, a job in the computing center finished before it had started. Not often. Once in a hundred thousand times, perhaps. The physicist who had reported it had added three question marks and, underneath, *I am aware of how this sounds*.

Zoé liked that physicist.

She put on her headphones without any music in them and began to read the logs. Other people read logs like a telephone book. She read them like a novel. You had to be patient, and not decide too early who had done it. After a while you got a feeling for the voices. This machine was always a bit late. That one talked too much. And there, on the third of June, in the middle of the afternoon, somebody said something that did not fit.

"Hello," said Zoé.

One line came from the future. It was only four hundredths of a second, but it was the future. She looked for its friends and found them, all on the same machine, and all in the afternoon. Never at night. Never in May, when it had been cold.

She pulled up the temperatures of that rack and laid them on top of each other, and there it was. When the machine got hot, its clock ran fast. When it cooled down again, the clock was corrected. In between, for a few minutes, it lived slightly ahead of everybody else, and if a job was handed over at just that moment, it arrived before it had left.

Everything else had gone away. The meeting had gone, and the heat, and the headache that she had been carrying around since eleven. There was only the thing itself, clear and small, and every piece of it had a reason. She wished she could stay in there.

She wrote it up in two polite sentences, attached the graph, and ordered a new board for the machine. In the comment field, she added: *Lettuce rejoice, it was only a clock that couldn't take the heat.*

She considered this. She thought it was extremely good. She closed the ticket.

"Was that the time traveler?"

Claire was standing next to the desk, with her blazer over her arm. It was the first time that Zoé had seen her without it. That was how hot it was.

"It was a clock," said Zoé. "It runs fast when it's warm. Like all of us."

"Five weeks," said Claire. "Three people." She bent down to look at the graph, and she really did look at it, all the way along the axis and back. "That's lovely work."

"Thank you."

"I'll bring up the retries again. Properly. With your name on it."

"It's fine. He'll put it in without the jitter, and it'll fall over, and then he'll have another idea."

Claire did not laugh. She took off her glasses and polished them on her sleeve, and without them she looked younger and more tired. "Are you all right, Zoé?"

"Me? Yes. It's just the heat."

She said it straight away, and it sounded quite natural. It was not even a lie. It was thirty-five degrees outside. Everybody was just the heat.

Claire looked at her for a moment longer than the answer needed.

"Go home at a normal time today," she said. "For once. That's not a suggestion."

* * *

The house in Ferney-Voltaire had four floors, and each one was hotter than the one below.

On the ground floor it was almost pleasant. The walls were thick there, and it smelled of cellar. On the first floor, someone was practicing scales on a trumpet, always the same five notes. On the second, a television was talking behind a closed door. By the third, Zoé had peeled off the top half of her leathers and was dragging the sleeves behind her, and on the last flight, which was narrow and made of wood, she could feel the roof before she could see it. It was like walking toward an oven that somebody had left open.

She unlocked her door.

She had two rooms under the slope of the roof. They were a bit shabby. The floorboards were gray, and there was a brown stain on the ceiling that was shaped like Portugal. If she stood up straight anywhere but in the middle, she hit her head, and she was not tall. The mattress lay on the floor under the skylight. On top of the wardrobe lay her violin case, which she had carried up in April and not opened since.

It was the first place that had ever been only hers. She loved it. She had told everybody so.

"Hello, everyone," said Zoé.

Everyone blinked. There was a small sensor on every wall, and one on the window, and one behind the fridge. They measured temperature and humidity and how much power she used, and sent it all to a little computer on the shelf, which drew it on the big screen opposite the bed. Other people had a picture there. In the corner stood the fan. It was a Dyson, and it had cost more than the bed. It was elegant and almost silent, and it was moving the hot air from one side of the room to the other with great dignity.

Thirty-four point one.

She put down her helmet and fought her way out of the rest of the leathers. They were black, a jacket and trousers that zipped together at the waist, and they had been made for people who fell off at high speed, not for people who stood at red lights in July. Under them she wore shorts and a T-shirt, and both were soaked through.

She stood in front of the screen and let herself steam. The curve had been climbing since noon. It would go on climbing until ten or eleven at night, although the sun would be long gone by then, because the heat needed all those hours to work its way through the roof. It had soaked into the tiles this morning, and it would come out of the ceiling just when she wanted to go to bed. You could calculate it. She had calculated it. It was off by eleven minutes, and she still wanted to know why.

"You are beautiful," she told the curve. "You're horrible, but you are beautiful."

She went into the kitchen, which was the other end of the room, and opened the fridge.

The cold came out and lay on her face and her neck. She closed her eyes. She stood like that until the fridge began to beep. There was mustard in it, and half a lemon, and a carton of oat milk. There was not really anything there that you could call a decision, so she closed it again.

The kitchen window looked out onto the wall next door, and with the shade behind it, it was as good as a mirror. A small woman with a black bob and blue ends looked back at her. Canvas shorts with too many pockets, a damp T-shirt, bare feet.

*Shoulders.*

She had straightened up before she knew it. She pulled a face at the window and went back to the other room.

The floor was cooler than the mattress. By about one degree; she had measured it. She lay down flat on her back on the boards, with her arms stretched out and her bare legs apart, so that nothing touched anything else, and held her phone above her face. She was in an oddly good mood. Her head felt light and quick, and everything seemed to be connected to everything else.

*I'd tell you a pizza joke,* she typed, *but it's too cheesy.*

By the time she had put the phone down, it had seven hearts. She picked it up again.

*Local woman slowly baked at 34 degrees. Turn once and serve with rice.*

*My apartment has two settings: off and gratin.*

Forty hearts. Fifty. Somebody she did not know wrote that she had saved their evening. Zoé laughed out loud, alone on the floor, and held up her hand to shade her eyes from the skylight.

The hand was shaking. It was only a little, a fine, fast tremble in the fingertips. She watched it with interest.

Too much coffee, she thought.

The number on the screen changed to thirty-four point four. Two floors down, the television laughed. She thought about the evening, and then the night after it, hour by hour, lying here and waiting for the curve to turn.

She got up. For a second the room went dark at the edges, and then it came back.

She climbed back into the leathers. They were still wet inside. She took her helmet and went.

* * *

The bike was a Honda CRF250L. It was ten years old, blue and white, and much too tall for her. At traffic lights, she stood on the toes of one boot. The man who sold it to her had asked twice whether it was for her boyfriend.

She rode north, and she cooked. In the leathers, it was like being ironed from the inside. She wore them all the same. She knew the friction coefficient of asphalt. The plain lay flat and yellow on both sides of the road, and the air was as thick as soup. It got no better in Gex, where people sat outside the cafés with red faces and did not move. But behind Gex the road tilted. It ran up into the forest, and there the bends began.

Zoé shifted down and leaned in.

She was good at this. Nobody had taught her. You looked at where you wanted to go and not at what you were afraid of, and the bike went there. Left, right, left, and the trees closed over her. After the fourth bend, there was a first cool breath, just a thread of it, like water from a spring. Then the heat closed in again. After the seventh there was another one, and that one stayed.

By the time she reached the open slopes, the sweat had turned cold inside the leather. She was shivering, and she was laughing inside her helmet.

At the top of the pass, there was a parking lot, a closed kiosk, and a low stone wall. She parked the Honda and sat down on the wall with her boots dangling over the edge. It was sixteen degrees. It smelled of grass and cows. She breathed in until it hurt, and it seemed to her that it was the first time today.

Everything lay below her. There was the plain with its toy villages, and Geneva in the haze, with the fountain as a tiny white scratch. There was the lake, a very long way of it. On the other side, the Alps stood in the last sun, and Mont Blanc was pink like something from a pastry shop.

If you knew where to look, you could find CERN. It was a handful of gray roofs. The ring you could not see. It ran under the fields, twenty-seven kilometers around, colder than outer space, and hardly any of the people down there with their barbecues ever thought of it. Somewhere among the gray roofs was a whiteboard that said *Thierry*.

It was very small from up here. That was what she liked about it.

And if you followed the shore of the lake, past the city and along the north side, there was a garden with a house in it. You could not see that, either. She knew that the light was on in the kitchen now, and that her mother was washing the rice for tomorrow. Zoé had spent two years there, in her old room with the pink walls, with her laptop and two physicists and no way out. They had been very kind to her. Every evening at seven, somebody had asked how it was going.

Her phone had shown a missed call from *Maman* since Sunday.

I'll call her tomorrow, she thought. When I'm not so tired.

She stayed on her wall while the pink went out over there, peak by peak. She did not want to go home. It was a strange thing to think, because she had wanted a home of her own so badly, and now she had one. It was full of clever little machines that knew everything about it. It was just that none of them had ever asked her how her day was.

*Well, whose fault is that,* thought Zoé. *You could program it.*

It was not a bad idea, actually. She thought about it all the way down, through the bends, into the warmth.

It was nearly ten when she got back. In the hallway she checked her letterbox, because she had not done so for a week or so. There was a pizza flyer and an envelope from the owner of the house.

She sat down on the bottom stair, where it was cool, and opened it.

*Dear tenants,* wrote Monsieur Berthod. He was pleased to inform them that the building was to be renovated from the ground up. There would be insulation for all outside walls. There would be a new roof. Zoé sat up. There would be an air-source heat pump for heating and, in summer, for *cooling*. There would be solar panels on the south side, and batteries in the cellar.

"Batteries," said Zoé to the stairwell.

She read it again from the beginning. It was the best letter she had ever had. The works would begin in autumn. The apartment on the top floor would be temporarily unavailable during this time, and the charges would be adjusted accordingly after completion. Next week, all apartments would be inspected by the architect in charge, Mme D. Dufer, to whom any questions should be addressed.

How big were the batteries? How thick was the insulation, and what kind? It was no use taking the light stuff. The light stuff kept the cold out in winter, but it let the summer straight through. You needed mass. You had to slow the heat down until it arrived in the middle of the night, when you could open the windows and laugh at it. Did Mme D. Dufer know that? Did Mme D. Dufer have *data*?

She ran up the four flights of stairs and did not notice how hot they were.

At a quarter past one in the morning, it was still thirty-one degrees under the roof. Zoé lay on the floorboards in her underwear with the laptop on her stomach. The Dyson turned its handsome head from side to side.

*Dear Madame Dufer,* she wrote. *I live on the top floor. I understand that you will be coming to look at the roof. I have been looking at it for three months, from below. I have the temperature in both rooms, every minute, since April, and humidity, and a few other things. I believe your roof has a delay of about nine hours, and I can show you why this is the worst number it could possibly have. If you would like the data, it's yours.*

She read it through. It was perhaps a little long. It was perhaps also a little odd. But somewhere out there was a person whose job it was to fix this roof, and there was a small chance that this person would want to know.

She signed it: *Zoé Cordelier, top floor (medium rare)*.

She pressed *send* before she could think better of it. Then she lay awake, and listened to the heat coming through the ceiling, right on time.

# Chapter 2: Inspection

By the following Thursday, the curve had stopped being beautiful.

On Tuesday it had been thirty-eight degrees in Geneva. The trams had run slowly because the rails were too hot, and the radio had told people to look in on their neighbors. Zoé had slept in the bathtub, twice. Today she was working from home so that she could let the architect in. She was sitting at her kitchen table in her "Supercooled" T-shirt, with her feet in a bucket of water.

At five past two, there were voices on the stairs.

She pulled her feet out of the bucket, wiped them on yesterday's shirt, and got into her boots without tying them. Then she opened the door and looked down.

Monsieur Berthod came first. He owned the house and lived somewhere cooler. He was a round, friendly man in a short-sleeved shirt, and he was dabbing at his neck with a handkerchief. "The last floor," he called back over his shoulder. "Thank God."

Behind him came a woman, and she was not even out of breath.

She was tall, and she walked up the narrow stairs as if they were wide. Her hair was dark blonde and lay in a braid around her head like a crown. She wore a pressed white shirt with the sleeves turned up exactly twice, tailored gray trousers, and site boots with steel toes. The boots were polished. Zoé had not known that you could polish those.

On the landing, the woman stopped. She did not look at Zoé. She laid her palm against the wall, up where the plaster sloped, and left it there, the way you would feel a child's forehead. Then she knocked on a beam and listened to it.

"Well," she said to the beam. "You've had a hard week."

Then she turned around. Her eyes went to Zoé's face, and down to the T-shirt, with the logo that was not quite the CERN logo, and the word underneath. One corner of her mouth moved.

*Shoulders. Laces.*

Zoé never thought about what she looked like. Now she knew it exactly, all of it. The untied boots. The wet hem of her skirt. The hair that she had cut the ends of herself, over the sink.

"Mademoiselle Cordelier," Berthod said, "this is Madame Dufer, our architect."

"Top floor," said Madame Dufer. "Medium rare."

She held out her hand. It was dry and warm and strong, and it held on to Zoé's slightly longer than it had to.

"I read your data," she said. "All of it. I have some questions."

Her eyes were brown. Zoé noticed it because she was looking straight at them and could not remember what one usually did next.

"All of it?" she said.

"I started on the train, and I missed my stop."

Under the skylight, they were green.

It was very annoying. Zoé could have sworn to the brown. But Madame Dufer was standing in the middle of the room now, in the only spot where a tall person could stand, with the white light falling down on her, and her eyes were as green as a bottle.

Zoé filed it under *cannot reproduce* and turned on the big screen.

"So this is July," she said. "The yellow one is outside. The red one is in here."

Berthod looked at the two lines with polite goodwill. Madame Dufer stepped closer and put on a pair of glasses.

"Nine hours," she said.

"Eight hours and fifty minutes. The sun is highest at about half past one, and it peaks in here between ten and eleven at night. Every day. It comes through the tiles, then there's a bit of glass wool from the seventies that doesn't do anything, and then there's me."

"So just when you want to open the windows and go to sleep, the ceiling comes on."

"Yes!" said Zoé. "Exactly! The ceiling comes *on!*"

"And if it took fourteen hours?"

"Then it would come out at four in the morning, when it's cold outside. You could just air it away. You'd need something heavy, though. Not that foam stuff. That's useless in summer. It doesn't have any mass."

"Wood fiber," said Madame Dufer. "Twenty-two centimeters. I'd calculated with sixteen."

"Sixteen gets you to maybe eleven hours. That would be worse! Then it would peak at half past midnight."

She heard herself say it, loudly, to an expert, about her own field. *Chin.* She waited for the friendly smile. *That's not really how we do things here.*

Madame Dufer took out her tablet. She worked something out, with a small crease between her eyebrows. It took a while. Berthod shifted from one foot to the other.

"You're right," she said. "Twenty-two." She crossed out a number and wrote down another one, and that was all. She did not make a joke about it. She did not explain how the mistake had come about. "What does your humidity do when it rains? I have a suspicion about that corner."

"Portugal?"

Madame Dufer looked up at the stain. "It is Portugal," she said. "It even has Lisbon."

After that, it became difficult to say who was asking the questions. Zoé pulled up the graph for a thunderstorm in June. Madame Dufer lay down on the floor, in her white shirt, and shone a flashlight up behind the paneling, and told her what she saw. Zoé wrote it down. They both began the same sentence about the north side, and stopped, and began again. It was like playing music with someone. She had forgotten that it could be like that. You played something, and it came back, and it was better.

"What does it all cost?" asked Berthod from the doorway.

"A lot," said Madame Dufer from the floor. "And then for thirty years, very little." She stood up and brushed the dust off her knees. She listed it for him on her fingers, clearly not for the first time. Insulation on the outside walls. The new roof. At the back, a balcony for each floor, on a steel frame that stood on its own feet, so that they did not have to touch the old wall. An air-source heat pump, for the winter and also for days like this. Solar panels on the south side, and batteries in the cellar.

"How big?" said Zoé.

"Thirty kilowatt hours."

"Oh," said Zoé, and had to sit down on the arm of the chair.

Madame Dufer had noticed the fan. She walked around it once. It turned its elegant head and followed her.

"That," she said, "is a very handsome machine for moving hot air around."

"I know," said Zoé. "It's basically management."

It just came out. There was a short silence, in which Berthod looked concerned. Then Madame Dufer laughed. She had a deep, surprised laugh that did not go with the shirt at all, and Zoé wanted very much to hear it again.

"You could have bought one of those portable units," Madame Dufer said. "With the hose."

"With the hose out of the open window, so that the heat comes back in. And it sounds like a plane. I did the math. It's a machine for being hot and deaf."

"And a proper one?"

"Needs a hole in the wall. I only rent."

"Yes," said Madame Dufer slowly. "You do."

Berthod wanted to have a look at the yard, where the balconies would go. They heard him on the stairs for a long time, one step after another, down into the cool.

It was quiet in the apartment without him. The Dyson whispered. Zoé realized that she was still smiling, and put it away.

"May I?" said Madame Dufer. She was standing in front of the screen again and pointed at a thin blue line below the other two. "What is this one?"

"Power. For the whole apartment. It's not really interesting for you, I just had it."

"This is the light."

"Yes."

"At four in the morning." Her finger moved to the next night, and the next, without touching the screen. "And here. And here. It was still thirty-three degrees at two o'clock on Tuesday." She turned her head. "You slept in that?"

"In the bathtub, on Tuesday," Zoé said. "It's better there. Enamel conducts really well."

It had always been a good story. She had already told it twice at work. But Madame Dufer did not laugh this time. She looked at the mattress on the floor. She looked past Zoé into the kitchen, at the clean stove, and at the one cup in the sink. She said nothing about it. She looked at Zoé, and that took longer than the roof had.

"When did you last sleep through a night?"

"That's only the data," said Zoé.

"No," said Madame Dufer. "It's you."

She said it gently, like someone pointing out an open zipper. Zoé looked at the screen, and for a moment it tipped over, like one of those pictures that are a vase and then two faces. She had always seen a curve there. Now she saw somebody getting up in the dark, and turning on the light, and sitting there. Every night. Somebody she would have been worried about.

She blinked, and it was a curve again.

"I should have asked first," said Madame Dufer. She had stepped back from the screen and taken off her glasses. "I need the temperature and the humidity for my work. The rest is your business. Shall I look at it, or would you rather I didn't?"

Nobody had ever asked her that. It was only data. Zoé gave it away the way other people gave away cake.

"You can look," she said.

"Think about it first."

"No, it's fine. Really."

Madame Dufer seemed about to say something to that. But the stairs were creaking, and Berthod came back, red and content.

"Plenty of room," he said. "It will be magnificent. I'm quite excited."

"So am I," said Zoé, and meant it.

"There is one thing we haven't talked about." Madame Dufer was putting the tablet into its case. Her voice was very pleasant. "The roof comes off at the end of September. That will take two months, if everything goes well. Where is Mademoiselle Cordelier going to live?"

Zoé looked from one to the other.

*Temporarily unavailable.* She had read it. She had actually read that sentence twice, and it had gone straight through her, like summer through glass wool.

"Ah," said Berthod. He dabbed at his neck. "Yes. Well. One would have to think of something. A hotel? Or some kind of boardinghouse. For two months?" He raised his shoulders and let them drop. "I don't know, to be honest. Perhaps with your family, Mademoiselle?"

"I'll manage," said Zoé.

It was out before she had thought about it at all. It was what she always said.

"I'm sure you would," said Madame Dufer. "But you won't have to. Monsieur Berthod is taking your home away for two months, and he'll find you a decent place for that time. And of course you don't pay rent for an apartment without a roof." She smiled at him. "We'll put that in writing, so that nobody forgets it. It makes everything so much easier later on."

Berthod did not look as if it made anything easier. But he nodded. It was remarkable. She had not raised her voice. She had said her sentence, and then she had simply gone on standing there, smiling, until there was nothing else for him to do.

He went first, down to his car and his air-conditioning. Madame Dufer stopped in the doorway. She was close enough for Zoé to notice that she smelled of something green and expensive, and of brick dust.

"I'm working for him," she said quietly. "Not for you. You should know that. But he'll want more rent when this is done, and he'll hope that you just sign. Find out what your rights are before you agree to anything. Will you do that?"

"Of course," said Zoé.

"That was quick."

"I'm a quick person."

"Yes. I noticed." The brown was back, here in the shadow, and there was something in it that could have been amusement. "I would like proper access to that data, please, and not in an email. Could you set that up for me? My office is in the village, two streets behind the château."

"I can come by tomorrow. After work?"

"Tomorrow," said Diane Dufer.

Zoé stood at the skylight on tiptoe, with her head sticking out into the sun. The tiles burned her hands. Down below, a tall white figure crossed the yard, stopped, put her head back, and looked over the roof for a while, from one end to the other. Then she raised a hand, without any surprise at all, as if she had known all along that someone would be there.

Zoé ducked and hit her head.

She sat on the mattress and rubbed it. The room was exactly as hot as before. There was some dust on the floor in the shape of a shoulder.

*Two months without an apartment,* she thought. *More rent.* That was bad. She really ought to think about that.

But thirty kilowatt hours! And twenty-two centimeters of wood fiber, because of her! No wonder her heart was beating like that.

It was a really exciting heat pump.

# Chapter 3: Backups

It was cool in the hallway, and nothing was humming.

Zoé stood just inside the front door with her helmet under her arm and listened. That was the first thing she did in any building, listen for the machines. There were none. No fan, no compressor, no rush of air from a grille. There were thick walls, old beams, worn red tiles on the floor, and a smell of wood and lemon. Outside, it was thirty-three degrees. The Honda was ticking in the sun in front of the house. In here, the sweat was drying on her neck.

She put her palm on the wall. It was cold, like the side of a big, calm animal.

*Clay plaster,* she thought. *They open up at night. All the way up through the stairwell, and out at the top.* She tilted her head back to look for the vent. Her shoulders had come down from somewhere around her ears, and she only noticed it because it hurt a little.

To her left, a staircase led up. Somebody had hung a thick red rope across it, the kind you see in museums.

"You tell him," said a voice behind the open door to her right, in fast French with something soft and foreign in it, "that if his mother has died again, I'm very sorry for his loss, that's the third time this year. And if he's not on that scaffolding on Monday at seven, I'll come and offer him my condolences in person."

On the other end of the line, a man laughed so loudly that Zoé could hear it in the hallway.

"I love you too. Monday. Seven."

The woman behind the front desk put down the phone. She had a great deal of copper-red hair, a great many freckles, and a green summer dress that had its hands full. She was round and strong and cheerful, and she took up her space as if it had been made for her. She saw Zoé. She looked at the black leathers, which were hanging open to the waist, and at the T-shirt that stuck to the ribs underneath, and at the wrist that was holding the helmet, and her whole face changed.

"God, love," she said, in English now, and in an Irish accent you could have spread on bread. "There's nothing of you. Sit down before you fall down."

It was probably kindly meant. It landed all the same.

"I'm fine," she said stiffly, also in English. "I have an appointment with Madame Dufer. I'm here to set up her access to the measurement data from Monsieur Berthod's building. I'd need a machine that's on all the time, and the credentials for your network. It would be a VPN, preferably, because I don't want to have my database open to the internet. It won't affect your work. It just sits there."

The woman had listened to all of this with her chin on her hand.

"I'm Aoife," she said. "I do the calendar, the invoices, and the men. I press the button and it either goes or it doesn't. Is there going to be a different button?"

"No. It's not about buttons, it's—"

"Then we're grand." Aoife stood up. She was still smiling, but not quite as much as before. "She's in the back. I'll show you, before you explain the door to me."

Zoé followed her down the corridor with hot ears. She had only wanted to be clear.

"It's all in here," said Diane Dufer. "Whatever it is."

She was wearing a gray linen dress today, sleeveless and very plain, and it looked as if it had cost as much as the Honda. She had shaken hands with Zoé, had said "Diane, please", and had shown her into a small room at the back of the house, where the files were. There were shelves up to the ceiling. There was a desk. Under the desk stood a computer the size of a suitcase, and on top of the computer stood a fern.

Zoé had left her leathers on a hook in the corridor. She crouched down in her shorts. The tiles were wonderfully cold under her knees. The fern was doing very well. It was nice and warm there.

"That's the server?"

"I think so. We have an IT company. Whenever we need something, they come and put another box somewhere." Diane considered it. "I believe there's one in the bathroom."

"And what's on this one?"

"Everything."

"What do you mean, everything?"

"The drawings. The contracts, the calculations, the invoices. Five years."

Zoé moved the fern to one side. She put her hand on the case. It was hot. Inside it, something was clicking, very quietly. It was a little sound, like a fingernail on a tabletop. *Tick. Tick-tick.* She knew that sound. Everyone in her line of work knew it, and nobody ever forgot it.

"Diane," she said carefully. "Where are the copies?"

"Which copies?"

Zoé sat down on the floor.

She thought of five years. She thought of forty houses, or a hundred, with families in them. She thought of a disk the size of a sandwich that was spinning seven thousand times a minute, had been spinning since who knew when, in the warm, under a fern, and was now asking in a small voice whether anyone had a moment.

"Zoé? You've gone quite white."

"Nobody," said Zoé, "saves anything until I say so."

"I'm sorry?"

"Nobody touches anything. Aoife, too. Don't open anything, don't close anything, don't turn anything off! Especially not off. If it stops, it might not start again." She was already unlacing her bag. "I need two disks. External ones, four terabytes, not the cheapest. There's a shop in the mall by the roundabout, and they close at seven. And a lamp. And a fan, a normal one. Do you have one?"

Diane looked at the clock. It was twenty past six. For one moment, she was the woman from the staircase, who said her sentence and waited until everyone did what she wanted.

Then she took her car keys from the hook.

"Two disks," she said. "Four terabytes. Not the cheapest."

"And a new cable! Blue on the inside!"

"Blue on the inside," said the architect Diane Dufer, and went.

She was back in twenty-five minutes. She had bought exactly the right thing. After that she held the lamp. Zoé lay on her back under the desk with a screwdriver between her teeth and got her hand into the case, and whenever she needed light, it was already there. Diane had knelt down beside her on the tiles, in the linen dress. She did not ask whether it would take long. She asked what the noise was. She asked what would happen if the disk died now, and what would happen if it died in an hour. She asked why nobody had told her.

"Because they only bring the boxes," said Zoé around the screwdriver. "Nobody ever asked them for a plan. You asked for a printer, and you got a printer. And it was always running, so everybody thought it was all right. It's like that everywhere. Something is running hot for years, and it's making funny noises, and as long as it still does its job, nobody looks."

She got no answer. When she turned her head, Diane was looking at her in the light of the lamp, with an expression that Zoé could not classify.

"What?"

"Nothing," said Diane. "Go on."

At ten to eight, the first bar appeared on Zoé's laptop. *4 percent.* She sat at the desk with her knees drawn up and did not take her eyes off it, as if she could push. *Tick,* said the disk. *Tick.* *7 percent.* If it died now, they had 2017. *11 percent.* Come on, darling. You're doing beautifully. One more night, and then you can sleep.

*31 percent.*

At some point, there was half a sandwich in her hand. It was good bread with a proper crust, and there was ham in it, and a lot of cheese. She chewed and watched the bar. *38 percent.* She reached to her left again, and there was the other half. That was practical.

*52 percent.* If it died now, they had everything up to the big school in Gex.

She licked some butter from her thumb. When she looked up, Aoife was leaning in the doorway with a kitchen towel over her shoulder, looking at the empty plate next to the keyboard. She was not looking at Zoé at all, she was looking past her. Behind Zoé stood Diane, with the lamp still in her hand, although it had not been needed for a long time.

The two women looked at each other. It lasted only a second, but quite a lot seemed to get said in it.

"What?" said Zoé again.

"Not a thing," said Aoife. She came in, took the plate, and went out again, and this time she did not say anything at all about sitting down or falling down.

At seventeen minutes past eleven, it said *100 percent*. Zoé made the computer count everything again, piece by piece, both copies. Then she put one disk into Diane's hand.

"This one goes to a different house. Not a different room. A *house*. Tonight."

"To Aoife's?"

"Aoife's is good."

Diane weighed five years in her hand. She had a gray streak of dust across her cheek and two dark circles on her dress, where she had been kneeling. She looked wonderful.

"I give orders all day," she said. "I'm good at it. I don't think anyone has sent me shopping since I was fourteen."

Zoé went over it in her mind. *Nobody touches anything.* *Not the cheapest.* She turned red from the neck up. "I'm sorry. I get a bit—"

"Don't," said Diane, "be sorry." And after a moment, "You should see yourself when you know what you're doing."

It was cooler on the way home, at last. Zoé rode with an open visor. At a red light, she noticed that she was singing.

They had simply believed her. She had said *it's burning*, and a grown woman had taken her car keys and gone.

* * *

Of course, one could not leave it like that.

There had to be a real server, one that was not older than the fern. There had to be a second copy at another place, one that made itself every night, without Aoife having to carry her handbag around like a bank messenger. That took Zoé the next two Fridays, and a Wednesday. Then the network needed doing. There really was a box in the bathroom. There was another one behind the washing machine, and nobody knew what it did, and when Zoé pulled the plug, the phones went dead.

In August, the building sites were closed. Half of France had gone to the sea. Diane sat at her drawing board with the windows shaded and caught up on everything that she had not managed since spring, and when Zoé crawled around under the furniture, she did not seem to mind.

Zoé wrote proper invoices, because Diane insisted on it. The first one was so low that Diane sent it back.

"You've made a mistake," she said. "There's a digit missing."

She hummed when she drew. She did not know that she did it. It was always the same few bars, and Zoé, under the desk, had an earworm for a week. She laughed at the T-shirts. She read every one of them carefully, right at the start, like the headline of the day. She got the Feynman diagram, and she got *There is no cloud, it's just someone else's computer*. At *I'm not arguing, I'm just explaining why I'm correct*, she raised an eyebrow and said, "To whom do I send this so that it's printed in my size?"

And she asked questions, and then remembered the answers. That was the strangest thing. "Has it fallen over again?" she would say, without looking up from her paper. It had, on the fourth of August, when Geneva had been even hotter than in July. Pasquier had put in his half of the idea. Everybody had waited politely for three seconds and had then trampled everybody else.

"And what did he say?"

"That it's the network."

"And the quiet one? Henrik?"

"Nothing. He never does."

Diane drew a line, slowly, along a ruler. "Hm," she said.

At six, there was always something to eat. Nobody made a fuss about it. Aoife just put it there. She still talked to Zoé as if Zoé were a stray cat that might bolt, and Zoé still answered her in paragraphs, and by the third week they had arrived at a tone that was so polite it could have been used to cut glass. But the bread was always good. Once, there was a bag of crisps next to it.

"No, thanks," said Zoé. "Garbage calories."

She had said it without thinking. Diane put down her pencil.

"What was that?"

"Crisps. Gummy stuff. You know. Sugar and air. It's garbage."

"*Garbage calories*," repeated Diane, delighted. She tasted the words like a wine. "That's magnificent. Aoife! Take away the garbage calories! The lady doesn't want them."

"The lady can eat her peach, then," Aoife called from the front.

From then on, it was a fixed expression in the house. Diane said it about petits fours at the bank and about a competitor's façade. Zoé laughed every time. It was a tiny bit strange to hear it in someone else's mouth, but it was only a word.

* * *

It was on a Wednesday in the middle of the month, at noon. The Honda was getting new tires, and the shortest way from the bus stop to the office led through the park.

"Hey," said somebody.

Under the plane trees lay a checkered blanket, and on the blanket, propped up on one elbow, lay Aoife. She was wearing a navy-blue dress with big white polka dots, and her shoes stood next to her in the grass, neatly side by side. In front of her lay a thick novel, and behind her stood a basket that could have fed a building site. She had raised one hand. She had not lifted her eyes from the page.

She moved over a little.

Zoé stopped. She was a bit early anyway. She sat down on the very edge of the blanket with her legs pulled up, so that she could get away quickly.

Nothing happened. Aoife turned a page. After a while, still reading, she reached behind her and began to put things in the middle of the blanket. Bread. A piece of cheese, a knife, and cold chicken in a cloth. Two peaches. She broke the bread, pushed one half across, and ate the other half herself.

She did not say *there's nothing of you*. She did not say anything.

Zoé could have told her that the plane tree lost its bark because it could not stretch. It was an interesting fact. She took a peach instead.

It was hot, but it was a green kind of heat, with moving spots of light in it. Somewhere a ball bounced. Aoife read the way that other people ate. Now and then, her mouth twitched, and once she laughed out loud, a short, dirty laugh, and shook her head over somebody in there. She did not explain it. Zoé did not ask.

The juice ran down to her elbow. She licked it off.

When she looked at the time, an hour had passed. She was lying on her back. She could not remember having done that. Her boots were standing in the grass, and above her the leaves were doing something slow and complicated, and she had not tried to calculate it.

"Right," said Aoife. She closed her book, shook the crumbs out of her dress, and put on her shoes, one hand on the tree. "Some of us have a phone to answer."

They walked to the office together and did not talk. At the door, Aoife said, "You'll want to wipe your chin, love," and Zoé said that she was perfectly aware of that, thank you, and so everything was as before.

Neither of them mentioned it to Diane.

* * *

The printer had two screws left.

It was a Friday. It was after seven. It had been thirty-five degrees again all week, and since noon the air had not moved at all. White towers of cloud stood behind the Jura. They had stood there every evening, and nothing had ever come of it. The shutters were half closed, and long yellow stripes of light lay across the floor of the front office. Aoife had gone home. She had stopped in the doorway with her handbag, had looked at Zoé, at the printer, and at the eleven parts that were lying on a newspaper in order of size, and had begun to grin. "Good luck with that, now," she had said, and it was not quite clear to whom.

Zoé blew some dust off a roller. The roller was fine. It had been fine before, too. She put it back in. Everything in this printer was fine. She had cleaned it anyway, and oiled something that did not need oil, and she had been thinking for some time now about what could be broken next week. The backups ran. The network ran. The phones worked, and there was no longer anything in the bathroom except a bath. She had tidied up this house so thoroughly that there was not one reason left to come here.

It was a stupid feeling. She had never been sad about a working system before.

*It's just a nice customer,* she thought. She put in the first screw. *It's just cool in here.*

She put in the second screw and pressed the button. The printer hummed, thought about it, and pushed out a perfect test page.

"The printer works," said Diane.

She was leaning in the doorway with her arms folded. She had changed. She was wearing a dress that Zoé had not seen before. It was dark green and quite simple, and it followed her all the way down. Her feet were bare. There were gold hoops in her ears, and in the striped light her eyes were as green as the dress.

"Yes," said Zoé. "It does now."

"It worked on Tuesday, too."

Zoé looked at the test page. It was a very interesting test page. The heat climbed up her neck and into her ears, and there was no screw left to turn.

"I printed forty pages on Tuesday," said Diane. She did not sound angry. She sounded as if she had been looking forward to this. "And last week the phone worked, the one you repaired. I said nothing, because I was enjoying it so much."

"Oh," said Zoé.

"I'm still enjoying it. But you've run out of furniture to lie under." Diane pushed herself off the doorframe. She walked past Zoé into the hallway, and there was the green, expensive smell again. She took hold of the red rope in front of the stairs and unhooked it. She let the end drop. It made a small, soft sound on the tiles.

"Stay for dinner anyway," she said.

# Chapter 4: Curve

There were seventeen steps. Zoé counted them, because it gave her something to do.

She had toner on her hands and dust on her knees. On her chest it said *I'm not arguing, I'm just explaining why I'm correct*. Ahead of her, Diane's bare feet went up, one step after the other, and the green dress moved around her calves. At the top there was light.

It was one long room, right under the old beams, and it was cool even up here. There was a table for ten people with nothing on it. There was a drawing board at the window. There was a gray sofa, one lamp, one picture. Nothing in here was there by accident. Zoé thought of her own two rooms, where the cables had a drawer of their own and everything else had to see where it stayed. *Shoulders,* she thought. *Don't touch anything.*

Then she saw the door at the end. It stood open, and behind it, it was like a different house. There were shelves of dark wood all the way up to the ceiling, and they were crammed with books, red, green, yellow, purple, two rows deep, with more books lying on top. There was a fireplace with a big cloudy mirror above it. There was a cream-colored chaise longue with curved legs, of all things, and it looked as though somebody had been lying on it for years, very comfortably, eating cherries.

"Ah," said Diane, who had followed her gaze. "Yes. That's where I keep the rest of me."

She held out a towel. Zoé wiped her hands. Then she had a glass of cold water in the right one, and when she had drunk it, she had a knife there instead.

"The tomatoes," said Diane. "Slices. Not too thin."

It was a good knife. Zoé stood at the kitchen counter and cut tomatoes, and noticed after the second one that her shoulders had come down. You could not do much wrong with a tomato. Next to her, Diane tore up some basil and did not look at her, and it was astonishing how much easier it was to talk to somebody who was not looking.

They talked about wood fiber. They talked about Aoife's roofer and his mothers. Diane cooked pasta with lemon, and she opened a bottle of white wine. "Not for me," said Zoé, and put her hand over her glass. "I've got the bike." Diane nodded, as if that were the right answer, and filled it with water. Then they sat across the corner from each other at the end of the big table, with the windows open and the swifts screaming outside. They were flying low. There was not a breath of wind, and the candle stood as straight as a pencil. Once, a long way off behind the mountains, something rumbled. Zoé had thought that she was not hungry at all. Her plate disagreed.

When there were only a few leaves left on it, Diane put down her fork. She laid it parallel to the knife. It looked like someone sharpening a pencil.

"I'd like to tell you something," she said, "before the evening goes any further. Then you'll know where you are, and you can decide what you want to do with it. All right?"

"All right," said Zoé. Her mouth had gone dry.

"I like women. Only women. I like you, very much, and I didn't ask you up here because of the printer." She said it calmly and in one go, but her thumb was rubbing the stem of the glass. "And Aoife and I sleep with each other."

A swift shot past the window, very close.

"It's been going on for a few years. It isn't a love story, or perhaps it is, but not the kind that ends in a wedding. We're very fond of each other. It's warm and it's easy, and I'm not going to give it up. She knows you're here tonight. I wanted you to hear all of that from me, and now. Not in three weeks, from somebody else."

Then she was silent. She did not add anything, and she did not take anything back. She just sat there and waited, very upright, and Zoé realized that it had not been easy for her. It would have been so simple not to mention it.

She checked inside herself for whatever it was that you were supposed to feel now. She was quite thorough about it. There was a lot going on in there, but jealousy did not seem to be running.

"Does she mind?" she asked.

"I asked her that. She said that if I let you ride home hungry, she would mind."

"And if someone wants to change something? Who decides?"

"The one it hurts, usually. We talk about it. She's better at that than I am."

"Are there other people?"

"At the moment, no."

"What do you do at Christmas?"

Diane opened her mouth and closed it again. Then she started to laugh, that deep, surprised laugh from under the roof. "She flies home to Cork," she said. "To five siblings and a goose. I work. No one has *ever* asked me that."

"I only want to know how it works."

"Yes. I see that." She wiped the corner of her eye with a knuckle. "Go on. Ask me the next thing."

Zoé asked. She got an answer every time, a straight one, even when Diane had to think about it first. She did not believe that anyone had ever told her so much truth over one plate of pasta. At home, people said *it's fine* and passed the rice.

"There's something else," said Diane at last. "About me. About what I like. It isn't anything bad, and it doesn't matter tonight, but I don't want you to think that this was the complete list. I'll tell you when it's time."

"Okay," said Zoé. She made a note of it, internally, with a flag.

"And now it's my turn. What about you?"

"What about me?"

"What do you want?"

It was a simple question. She had a degree in computer science. Zoé looked for the answer in the place where it ought to have been, and there was just an empty shelf with a label on it.

"I don't know," she said. "I've never... There was a boy, at university. For four months or so. He was nice. It was fine."

She heard it herself. The word lay there on the big empty table between them.

"Fine," said Diane, very gently.

"You're not surprised."

"No."

"Since when are you not surprised?"

Diane turned her glass a little, and the corner of her mouth moved, exactly as it had on the landing. "Since the stairs," she said. "You looked at my boots like other people look at a cake."

It was after eleven when they stood downstairs at the front door. It was open, and the night stood in front of it like a wall, black and hot. Across the street, the Honda leaned on its stand under a streetlamp. There was not one moth. Nothing moved, and it smelled of dust. Over the Jura, the sky lit up without a sound, and went dark again.

Zoé had climbed back into her leathers. The jacket was still hanging open. She held her helmet in front of her stomach with both hands. She knew how to say goodbye. You said *thank you for dinner*, and you said *see you on Friday*. But there was nothing left to repair on Friday.

"Zoé," said Diane. She stood on the doorstep, and it made her even taller. "May I kiss you?"

*Yes,* Zoé wanted to say. She had the word ready.

There was a crash. It was not the storm. It was her helmet, rolling away over the tiles. She was standing on tiptoe in her boots, and her mouth was on Diane's mouth, and she had absolutely no idea how that had happened.

It was soft. That was all she could think. Nobody had told her that it would be so soft. There was no stubble and no chin that wanted to get somewhere. There was lemon and wine, and a breath that was not quite steady. She pulled back a couple of centimeters, startled, and looked at Diane, and Diane looked back at her and did not move at all.

A drop fell on the doorstep. It was as big as a coin. There was another one, and then the whole street turned white, and the thunder came down right on top of them, so hard that the door shook.

Zoé kissed her again, and this time she was there for it.

And the sky broke. After nine weeks it simply let go, all of it at once. The rain fell like gravel. It roared on the roofs and shot out of the gutters, and a wind came down the street, a cold one, a truly cold one, and slammed every shutter in the village. It blew right through the door and through Zoé's wet T-shirt, and she had goose bumps from head to toe and could not have cared less.

It was not short anymore. Diane's hand came up and lay against her neck, just under the blue ends of her hair. She did not pull. She only held her there, with four warm fingers and a thumb, and something ran down Zoé's back, all the way into her heels. Her own hands had no idea where to go. They tried the air. They tried Diane's arms. In the end, they held on to the front of the green dress with both fists, as if it were the handrail of a bus.

Someone made a small noise. You should not have been able to hear it in all that din. It had been her.

The lightning moved off over the lake. They did not see much of it. When the thunder had to be counted, and then counted for longer, and when the roar had turned into ordinary rain, and the rain into dripping, they were still standing there.

Diane let go of her. She did it slowly, and took half a step back until she was standing against the doorframe. Her braid had come loose on one side, and she was out of breath. She had climbed four flights in a heat wave and not been out of breath.

"Now," she said, and had to clear her throat. "Now you're going home."

"What? Why?"

"Because I want you to think about it with a clear head."

"My head *is* clear!"

"Your helmet is in my umbrella stand."

Zoé looked. It was.

Diane got it out for her. Then she reached for the open jacket and brought the two sides together. She put the zipper in at the bottom, and drew it up, tooth by tooth, over the stomach, over the T-shirt with its big words, up to the throat. She closed the snap on the collar. She tugged at it once, to see if it held. It was tight and warm, and Zoé stood completely still. She had not thought about anything at all for perhaps ten seconds.

"There," said Diane quietly. "Ride carefully. Write to me when you're upstairs."

The street was steaming. There were leaves everywhere, and the air tasted of iron and wet stone, and it was *cool.* It was one point four kilometers. Zoé rode it at thirty, with both hands on the handlebars, like someone carrying a very full bowl.

* * *

She slept for two hours, and it was not the roof's fault.

It was the first cool night since June. All of Ferney-Voltaire had slept like the dead. She had left the skylight open, and the bottom end of the mattress was soaked, and she had not noticed that until three in the morning.

At seven, Zoé sat cross-legged on the dry end, in a sweater, with a cup of coffee in her hand and her hair standing up on one side. The air that came in from above smelled washed. She did what she did every morning. She looked to see how everyone was.

The yellow line, the one for outside, had fallen off a cliff. It had lost fourteen degrees in half an hour. On any other morning, she would have framed it. The red line was limping after it. The fridge had opened once, the window twice. She scrolled on. Right at the bottom, there was a line that she never really looked at. It came from her watch. An app on her phone fetched it out of the health data and passed it on, because she had wanted to see if that could be done. It could. After that it had not interested her anymore. It was the line of her pulse, and it was usually as exciting as the coast of Holland.

There was a mountain in it.

"What are you?" said Zoé.

She put down her coffee and zoomed in. It was yesterday. It began at about ten past seven in the evening, quite suddenly, with a sharp step. She looked for the cause, one after the other, as you do. Sport? No. Stairs? There were seventeen steps, and that was nothing, she did seventy to get home. Coffee? The last one had been at noon. A bug in the sensor was always possible, but the sensor had been fine at seven.

Ten past seven. What had happened at ten past seven?

*The printer works.*

Zoé sat very still.

Then she took a pen, and because there was no paper within reach, she wrote it on her leg. 19:10, printer. 19:14, stairs. Here it got calmer, a gentle slope down, that had to be the tomatoes. 20:40, a peak. *I like you, very much.* Another one right behind it, a smaller one. *What do you want?* Then a long, uneasy plateau. And then, at eight minutes past eleven, in the very same minute in which the yellow line fell, it went straight up, like the north face of the Eiger, and stayed there. It stayed there for *thirty-one minutes*. If you laid the two on top of each other, they made an X. There was one strange, deep notch at the end, where someone had closed her jacket. Then there were one point four kilometers of ride, and the pulse of a rabbit until half past two in the morning.

The curve was not subtle. You could have shown it to a first-year student. You could have shown it to *Pasquier*.

She slid off the mattress onto the floor and leaned her back against the wall.

You could argue with a feeling. She always did. She was tired, she was flattered, it was the heat, it had been a long week. She was really good at arguing. But this was a measurement, and she had not even known that she was being measured.

"Oh," said Zoé.

And then she went back. She could not help it. When you had found a bug, you looked to see how long it had been there.

There was Élodie, in the lab course in the second year, who had always rolled up her sleeves. Zoé had swapped with someone to be able to work with her, because Élodie was *so careful with the laser*. There was the summer at CERN, and the Italian doctoral student with the deep voice, whose talk about calorimeters she had gone to three times. There was the singer whose poster had moved with her four times, and she did not even like the music that much! There was a whole folder of women whom she had found *interesting*. She had never opened it, because there had been a perfectly good label on it.

And there was Julien, who was nice, and who had brought her croissants. She had lain next to him and waited for the thing to start that everybody was always talking about. She had thought that it was like being tone-deaf. Some people simply did not have it. It was not a tragedy. One could live very well without it, one had mathematics.

*It was fine.*

It had never been broken. It had only been plugged into the wrong socket.

The laugh came up from quite far down. It shook her until she had to put her forehead on her knees, and until it was not only a laugh anymore. She sat on the gray floorboards in the cool air, with writing all over her thigh, and laughed, and wiped the tears off with the back of her hand. Above her, Portugal hung on the ceiling, and on the wall there was a mountain in the coast of Holland. She was twenty-four years old. She liked women. It was as clear as water.

"Hello, everyone," she told the sensors. "I'm gay."

Everyone blinked.

It took her forty minutes and four versions to write the message. The first one was too long. The second had footnotes. The third one said only *hi*, and she was ashamed of it. In the end, she took a screenshot of the mountain. She cut off the axes, so that nobody could tell what was being measured, or how high it was. Under it, she wrote:

*I have thought about it with a clear head. I have data.*

She pressed *send*, threw the phone onto the mattress, and put a pillow on it.

It took one minute. She heard it buzz through the feathers.

*I look forward to your presentation,* Diane had written.

At the very bottom, on the screen on the wall, the line made a new little step.

# Chapter 5: Tender

The helmet would not go on over the braids.

Diane had tried it from the front and from the back. She stood in the street in front of her house, in slim black leather trousers and a black leather jacket, with Zoé's spare helmet sitting on top of her crown like an egg on a nest, and she looked as if she were about to complain to the manufacturer.

"It's the hair," said Zoé.

"I had gathered that."

It was the last Saturday in August. The storm had broken the heat for good. It was still summer, but it was one that you could live in. A week had gone by, with forty-one messages, and Zoé had counted them. She had asked whether she could show Diane something. *Wear leather, if you have any,* she had written, and had noticed about a minute later how that sounded.

Diane had some. It fitted her very well. Zoé had been trying for ten minutes to look only at the helmet.

Diane sighed. She gave the helmet back, reached up, and began to take out the pins. She put them between her lips, one after the other. Then she pulled the braid down, combed through it with her fingers, and shook her head once, and it all came down, heavy and dark gold and slightly wavy. There was a surprising amount of it. It fell over her shoulders and went on falling, all the way to the small of her back.

Zoé put the key into the ignition. It did not fit. She turned it around. It still did not fit.

"That's the key to your letterbox," said Diane.

She was a terrible passenger. She sat behind Zoé as upright as a candle, with two polite fingers on Zoé's jacket, and when the first real bend came after Gex, she leaned the other way. The Honda gave a lurch. In the second bend, she did it again. Zoé pulled over onto the gravel, put her foot down, and opened her visor.

"You're steering," she said over her shoulder.

"I'm not doing anything."

"You are. You're trying to keep us upright. But we don't want to be upright. If I lean, you have to lean too. Look over my shoulder, where I'm going. And hold on properly! With your arms. All the way round."

There was a pause.

"I'm not used to this," said Diane.

"I know," said Zoé. "It's great, isn't it?"

Two arms came around her waist. She felt Diane's breasts against her back, through two layers of leather, and the hard edge of a helmet against her own. In the next bend, there was still a bit of resistance. In the one after it, there was less. And then Diane let go of whatever she had been holding on to, and they went into the curve together like one single heavy animal, and Zoé heard her laugh, right next to her ear.

The plain stayed behind. The forest came, and the cool places.

On the wall at the top of the pass, there was room for two. Zoé had never tried it out. The lake lay under a thin haze, and paragliders were hanging over the slope, red and yellow. Diane sat down next to her, a bit stiffly. Her hair was a disaster. Her nose was red, and there was a fly on her cheek. Zoé had to look at the lake for a moment, because she had never seen anything so beautiful, and she did not mean the lake.

"This is where I go," she said. "When it's too hot. Or too... when there's too much of everything. It's the only place where I can breathe in all the way." It sounded odd when you said it aloud. "I haven't shown it to anyone."

Diane did not say anything clever. She breathed in, all the way, and out again.

"Thank you," she said.

They ate the sandwiches that Aoife had packed. There were three. One said *D*, and one said *Z*, and on the third one it said *ALSO Z*, underlined twice. Zoé ate the first one with her boots dangling. It was cheese and pear. She was so happy that she had started on the second before she knew it.

Then she wiped her fingers on her T-shirt and got up. She had opened her leathers and knotted the sleeves around her waist. She stood in front of Diane, with the entire Lake Geneva at her back. She had written it on her hand, just in case.

"I was going to give a presentation," she said.

"I've been looking forward to it all week."

"It has three points." Zoé cleared her throat. "One. I like women. I didn't know that. I have a chart, and I also went through the archives, and it's very well supported. Two. I like *you*. That one's from the same chart."

"And three?"

She did not need the hand. "Three. I'd like to come upstairs tonight. Please."

The wind blew a strand of dark gold hair across Diane's face, and she did not push it away. In the sun up here, her eyes were neither one thing nor the other. They were like the lake, where it got deeper.

"Are you sure?" she said.

"I have data," said Zoé.

* * *

They had eaten, because Diane had insisted on it, and Zoé could not have said what. Now the windows in Diane's bedroom were open, and it was that last blue hour before the dark. The bed was wide and white. There was a lamp on a chair. That was all there was.

Zoé stood in front of it with her arms hanging down. She had been fine on the stairs.

"I don't know how it goes," she said.

"There isn't a procedure." Diane had come up to her. She had washed the fly and the road off her face, and she had left her hair down. "We go slowly. You say if you don't like something, and you say if you do like something. That's all. May I take off your boots?"

"My *boots?*"

"I've been wanting to since July."

And she knelt down on the floorboards, in her good trousers, and undid the laces. She took her time. She loosened them all the way down, drew the left boot off by the heel, then the right one, and set them next to each other beside the bed. Then she laid her cheek against Zoé's knee for a moment, and Zoé felt the warmth of it on her bare skin, and that was when she stopped being afraid.

"May I?" said Diane at the T-shirt, and "May I?" at the shorts. She asked every time, and every time she waited for the answer. She drew them down Zoé's legs, and kissed the red line that the waistband had left on her stomach. When the bra was gone too, Zoé's hands came up by themselves to cover the rest.

*Stomach,* she thought. *Shoulders.* She waited for the sentence. There was always a sentence. *You're so thin.* Or else, *you're perfect,* which was the same sentence in a prettier dress.

Diane looked at her, all of her, from the top to the bottom and back again. She was in no hurry.

"There you are," she said.

That was all. Zoé let her hands drop.

Then Diane took off her own clothes, without any fuss, like someone who is at home, and Zoé forgot about herself entirely. She had known that women had tits. She had two of her own. But these were Diane's, full and heavy and pale, with a tan line above them from the building sites, and she was allowed to touch them. They were so soft that she laughed out loud.

"What is it?"

"Nothing. It's only... Why does nobody *say* that?"

They lay down. Skin on skin, all the way down, that alone would have been enough for a week. Diane kissed her on the mouth and on the throat, and she kissed her way around each breast in turn before she closed her lips over the nipple, warm and wet, and sucked on it lightly. It went through Zoé like a slow wave. She explored whatever she could reach, the long back, the dip at the end of it, Diane's ass, which was firm and round and fitted her hands. She learned that Diane shivered if you breathed behind her ear. She learned that a woman's thighs got softer the higher you came, and hotter, and then suddenly slippery.

"Oh," she whispered. "Is that because of me?"

"Who else is here?" said Diane, rather hoarsely.

She showed Zoé what she liked, with her hand on top of Zoé's hand. Here, and not so fast. Yes. She was so wet that Zoé's fingers slid by themselves. It was like learning a very good instrument. You did something, and it answered. When Diane came, she did it with her eyes shut and her lips pressed together, and only her hips gave her away, and her hand, which almost broke Zoé's fingers.

And then it was Zoé's turn. She lay on her back, and Diane lay half on top of her and stroked her with two fingers, slowly, round and round, never quite where Zoé expected her. She watched Zoé's face as if it were something she did not want to miss. It built up very gently. It was like being carried up a hill. Zoé held on to her shoulders. When she got to the top, it just happened, quietly and in long, warm ripples. She came with her face in Diane's neck and her mouth open, and did not make a sound.

*So this is it,* she thought. Her eyes were wet. *That's what they all meant. It's true.*

It was as good as she had hoped. It was even better. She was so grateful that she did not know what to do with it.

They lay there, and it got dark. Somewhere, somebody was closing the shutters. Diane had an arm around her and was drawing something on her back, a floor plan by the feel of it.

"Good?" she said.

"Very good," said Zoé, and she meant every letter of it.

She raised herself up on her elbow. She still wanted to say thank you, or perhaps she wanted to start again from the beginning. She reached for Diane with both hands, too fast, too eager, and hit her on the nose.

"Careful," said Diane, laughing, and caught her wrists.

It was only to protect her nose. She caught them both, rolled over, and pressed them down into the pillow, one on the left and one on the right of Zoé's head. She was much stronger than she looked. She lay on her with her whole weight.

And Zoé made a sound.

It was not a sound that she knew. It was low and quite raw, and it came from somewhere under her ribs. Everything in her had contracted at once, so hard that it almost hurt. She lay there with her eyes wide open. She could not move her hands. She tried it, just a bit, and they were really held, and then it happened again, all the way down between her legs.

Diane had gone rigid.

It was so quiet that Zoé could hear the lamp. She saw the face above her in the half dark, and the hair hanging down on both sides like a curtain, and in between, very close, those eyes. Something moved in them. It looked like someone who has been speaking a foreign language all day, politely and well, and suddenly hears a word from home.

Then Diane bent down to her breast, to the same nipple that she had been so gentle with. She put her lips around it. But this time it was not her lips.

She bit.

It was not hard. It was a small, precise, bright pain, and Zoé's whole back came up off the bed.

"*Ah!*"

She was gasping for breath. She had felt the first one in her body, like a wave. This one was everywhere, it was even in her teeth. What *was* that? She was a bit frightened. It did not feel like something new. It felt like something that had been standing behind a door the whole time and had only waited for someone to stop knocking so politely.

Diane raised her head. She had not let go of the wrists. If anything, her grip had got a bit tighter.

"That," she said slowly. Her eyes were so green that there was almost no brown left in them at all. "Yes?"

Zoé nodded. She nodded several times.

Nothing happened. Diane lay on top of her and looked at her and waited.

"With words," she said.

It could not be that difficult. It was one syllable. She had used it a dozen times that evening, *may I, yes, may I, yes*, and it had cost nothing. This one was right at the bottom. She had to go and get it. Her face was burning. It was one thing if your body did something like that, all on its own. It was quite another to put your name to it.

"Yes," said Zoé.

It was barely audible.

"Good," said Diane, and it ran down Zoé's spine like warm water, that one small word.

She took both wrists into one hand, above Zoé's head, and leaned on them. She pushed a knee between Zoé's legs. She did nothing that she had not done before, she had only stopped asking for permission for every inch. She held Zoé down and bit her, on the breast, on the side of her neck, and in the soft part of her shoulder, and she always looked up afterwards to see her face. And with every bite Zoé got louder. She heard it, and it was like listening to someone in the next room. She pulled at the hand that was holding her, not to get away, only to feel that she couldn't.

When Diane's other hand slid down between her thighs, it was soaking wet there.

"God," said Diane under her breath, and it did not sound controlled at all.

This time she did not go round and round. She pushed two fingers into her, deep, and her thumb lay exactly on the spot, and she fucked her with steady, firm strokes, with her whole arm behind it, while Zoé dug her heels into the mattress and came up to meet her, again and again. There was nothing for her to do. There was nothing she could have done wrong. She was held, and she was full, and there was a hot line running from her wrists right down to that thumb. "Please," somebody said, and "yes," and "please, please," and it was her, it was all her. Then Diane's teeth closed over her nipple once more, a tiny bit harder than before, and it all went white.

She was not quiet this time. A dog started barking down in the village.

It took quite a while until she was all there again. Her legs were trembling. Diane had let go of her hands and was holding her face instead, and was kissing her forehead, her eyelids, and the corners of her mouth, as if she were counting something.

"Still there?" she whispered.

"I think so," said Zoé. She looked at the ceiling. There was a beam. That was a good, reliable thing, a beam. "What was that?"

"That," said Diane, "was you."

She pulled up the sheet, and then she pulled Zoé against her, and asked nothing more. But it was a long time before her heart slowed down. Zoé had her ear on it. She would have liked to see the curve.

* * *

On Sunday morning, there were church bells, coffee, and an unreasonable amount of apricots.

Zoé sat at the end of the long table. She was wearing a white shirt of Diane's that went down to her knees, and there was a small, dark bruise on her left breast, the shape of a crescent moon. She had discovered it in the bathroom mirror. She had looked at it for quite a long time. *Stomach,* the mirror had begun as usual, and she had said, *Not now, I'm busy.*

She had spent a while in that bathroom in general.

"I looked at last night," she said.

Diane was slicing bread. She was already dressed, and the braids were back where they belonged. "I beg your pardon?"

"At the pulse." Zoé held up her wrist with the watch. "There are two peaks. The first one is lovely, it's round, it's just what you'd expect. I'd put that one in a textbook." She drew it in the air with a piece of apricot. "And then there's the second one. It's half as high again. It starts at ten fifty-two, practically vertical. There's nothing in front of it. No approach at all. It isn't explained by the current model."

Diane had taken a sip of coffee, and that had been a mistake. She coughed until Zoé patted her on the back.

"Ten fifty-two," she said, when she could speak again.

"That's when you took my hands."

Now it was out. Zoé sat down again and looked closely at the butter. She had put it as a technical question, but it was no less true for that, and they both knew it.

Diane did not laugh. She put down the bread knife and dried her eyes, and then she sat down, not at her own place, but on the corner next to Zoé.

"I noticed it too," she said. "I didn't need a watch for it." She paused for a moment. "I told you that there was something about me that wasn't on the list yet. That was it. Well, a part of it. I liked it very much, Zoé. Probably more than you. I lay awake for half the night."

"Because of that?"

"Because I wanted to do it again. And because it's not something that you should just slide into, because the evening was nice, and you smelled of the sun. There are things you ought to know first, and things that I want to ask you. I'd like to talk about it properly."

"Then let's talk about it!"

"Not today."

"Why *not?*"

"Because today you'd say yes to everything."

That was absolutely correct. Zoé would have said yes to skydiving. She pushed out her lower lip. She was an adult, she had a chart, and she had slept wonderfully. She did not see why she should have to wait for something that so obviously *worked*.

Diane buttered a slice of bread. She laid half an apricot on it, considered it, added the other half, and pushed the plate across the table until it touched Zoé's hand.

"Eat," she said. "Then be impatient."

Zoé ate.

It was very good bread. The bells had stopped. The sun was lying on the table, and she chewed, and there was nothing that she had to do. How strange. She had been about to explain something, something quite urgent, with several arguments. And then there had been that voice, one word long, and the arguments had all sat down again.

Why was that so restful?

She thought about it as far as the second slice. She did not get any further.

On Monday, just after eight, she stopped by the office on her way to work, because she had forgotten her watch charger. She had put on a scarf. Aoife looked up from her invoices, looked at the scarf, and at the sunshine outside. She looked at Zoé's face.

"*Finally*," she said to the ceiling, with feeling, and went to put the kettle on.

# Chapter 6: Quiet

"And then he said I shouldn't be so *emotional* about it!"

Zoé had been talking since the front door. She had talked all the way up the seventeen steps, past Diane, who was standing at the stove, once around the big table, and back again. It was the second week of September, and it was pouring. She was dripping on the floorboards.

"I wasn't emotional! I was *loud,* because he was talking at the same time. The whole thing was down for two hours and ten minutes. I said that it's because of the three seconds. All of them wait for the same three seconds! You could see it on the graph. You could see it from the *moon!* And Henrik was sitting right there, and he didn't even, and then Pasquier says we should look at the network again, and I said it's not the network, it has never once been the network, and he puts his hand on my arm and says, now don't be so—"

The stove clicked. Diane had switched it off.

"Zoé."

"—and Claire wasn't there, she was in Lyon, and so of course nobody—"

"Sit," said Diane.

She did not say it loudly. She pointed at the chair at the corner of the table.

"Eat," she said. "Then talk."

Zoé sat.

It was quite strange. She had not decided to do it. The chair was there, and then she was on it. In front of her stood a bowl of soup, orange, with a swirl of cream. She had a spoon in her hand. The bowl was so warm that it almost hurt her cold fingers, and she put both hands around it.

She ate a spoonful. It was pumpkin.

Diane sat across from her and ate as well. She did not say anything. She did not ask what Pasquier had said then. The rain was running down the windows. There was a piece of bread next to the bowl, so Zoé ate that, too.

About halfway down, she noticed it.

It was quiet.

It was not only quiet in the room. It was quiet *in there.* She held still, with the spoon in the air, and listened. Something was missing, some noise that had been running all day, and all week, and probably for a good deal longer. It was like when a fridge stops, and only then do you hear that it was on. There was no Pasquier. There was no graph. There was no list, and no *shoulders.* There was only soup.

She did not dare to move, in case it came back.

"More?" said Diane.

"Yes, please," said Zoé.

* * *

She found it at home, just before midnight.

By now, she was looking at that line every day. She knew what to expect. Diane meant a peak, that was well established, and she had a small collection of them. She scrolled to seven o'clock, already grinning.

There was no peak. There was a hole.

At four minutes past seven, her pulse fell. It did not drift down as it did on the sofa. It dropped as if someone had pulled out a plug. It went down, and stayed down, in a long, flat, even line. It was lower than when she watched a film. It was lower than when she was *asleep.* It stayed there for almost an hour, until she had stood up to do the dishes.

That was not possible. Zoé took the watch off, cleaned the sensor, and put it on the other wrist. She checked whether the app had lost any packets. It had not lost anything.

She had needed five minutes for the first curve. It was desire, any child could have seen it. But this? Someone had told her to sit down. She was twenty-four, and she could not stand being told what to do. She had an entire T-shirt about it.

Next to the hole she wrote three question marks. She lay awake over it until two.

In the morning, she sent the graph to Diane. She left the axes on this time.

*I'd like a second opinion,* she wrote.

* * *

Diane had printed it out.

It lay on the long table between the teacups, on good paper. It was Sunday afternoon. Diane was wearing a gray skirt and a black sweater, and her braids were immaculate. She had asked Zoé to come at three. *To talk,* she had written. *With clothes on.* Now she moved the teapot a little to the left. Then she moved it back.

She's nervous, thought Zoé. It made her nervous as well.

"I noticed it, too," said Diane. "On Wednesday. I don't need a watch for you anymore, your face is quite enough. It all went smooth." She laid a finger on the edge of the hole. "To be honest, I had noticed it before that. With the tomatoes. And at breakfast. I could simply have gone on with it. I'd tell you to sit, and you'd sit, and we'd both feel wonderful. I thought about it."

"But?"

"But you'd have been the only one of us who didn't know what we were doing. That isn't fair." She took a breath. "It's called power exchange. Or dominance and submission, if you want to look it up, and I know you will. It means that one person hands over the control for a while, and the other one takes it. On purpose. Because they both like it. I'm the one who takes it."

A drop ran down the outside of the teapot. Zoé watched it.

"In bed?" she said.

"In bed, yes. Holding you down. Telling you what to do, and when. Making you wait. A bit of pain, if it's the sort you like. I like ropes. I like latex, on me and on somebody else." She did not lower her voice for any of it, but there was some color in her cheeks. "And sometimes outside of bed. I'd like to dress you. I'd like to decide what you have for dinner. I'd like to look after you, because you're not very good at it, and I am."

"So you'd be doing it for me."

"No," said Diane. "Heavens, no. I'd be doing it for *me.* I want you, and I want you like that. I'd enjoy myself enormously. It just so happens that it seems to be good for you as well."

And that, of all things, was when Zoé relaxed. People who only wanted what was best for you were dangerous. You never knew what you owed them in the end. But this was an honest offer with two sides to it. You could read it through. You could check the math.

"What can go wrong?" she asked.

Diane did not answer straight away.

"I'm not as experienced as I sound," she said. "I've done it, but not a lot, and not all of it was good. There was someone a few years ago. Solène." On her right hand she wore a narrow gold ring, and she turned it once around her finger. "There was something that I ought to have noticed, and I didn't."

Her eyes had gone dark. It was not the light, because the light had not changed. Zoé waited for the rest of the story.

"So it only works if we're honest with each other," said Diane, and picked up the teapot. "Both of us. All the time, and especially when it's unpleasant. If something's wrong, you have to tell me. I can't lead someone who's hiding from me. That's the only rule that really matters."

*And you?* thought Zoé. *What did you not notice?* But the tea was being poured, and the moment had gone. She could have said it aloud. It would have been an excellent opportunity.

She put it in the place where she put things like that, and took a biscuit.

* * *

She read for three days.

She read forums, and two books, and a really very good scientific review article. She learned a lot of words. Some of what she read made her laugh, and some of it made her close the laptop and walk around the block. Mostly she had the feeling that she was reading the documentation for something she had been using wrong for years.

On Wednesday evening, she put a sheet of paper on the long table. It had two columns.

"I have questions," she said.

Some of them were rather technical. Diane answered those, too. She went to fetch a pair of handcuffs to explain why she did not like them, and Zoé tried out the lock and explained why it was no good. They laughed a lot. By about the middle of the page, it was no longer strange at all.

"We need a word," said Diane. "One that stops everything. At once, without any discussion. It can't be *no* or *stop,* because you might say those just because it's nice. It has to be something you'd never say in bed."

Zoé considered it. "Segfault."

"What on earth is that?"

"It's when a program reaches for memory that doesn't belong to it. Then the system kills it. Immediately. It doesn't ask."

Diane said it silently, trying it out. It clearly pained her. "It's hideous," she said. "It's perfect."

She poured more tea.

"And no alcohol," she said. "If one of us has been drinking, we don't play."

"Not even a glass?"

"Not even half a glass. I have to see how you are, and you have to notice how you are, and wine makes everybody worse at it. I don't argue about that one." Diane put down the teapot. "Alcohol turns you instantly vanilla."

Zoé knew the word. It had been in the second book. "And then what? Do we play cards?"

"Then we go to bed like other people," said Diane. "I'm told that it's very nice."

*Ethanol,* wrote Zoé in the left-hand column. *Automatic downgrade.*

So this was what they agreed on. When Zoé was with her, Diane decided what they ate and when. She decided what happened in bed. She would be allowed to dress her, slowly, piece by piece. "Not the boots," said Zoé. "The boots we'll discuss," said Diane. She did not decide anything about Zoé's work or her money, or whom she saw. "Never," said Diane. "Not even if you ask me to."

She put down the pen.

"One more thing. Can you say no to me?"

"Of course," said Zoé.

Diane looked at her with her head a little to one side.

"Of course I can," said Zoé again. She sat up straight and smiled. She wanted it so much.

"All right," said Diane.

Perhaps there was something else that belonged on that list. Zoé thought of it briefly on the way downstairs. It was old, though. It was so long ago, and it was over. You did not have to tell people about every bone you had ever broken.

* * *

From the top of the scaffolding, you could see all the way to the lake.

It was a clear, cold day in the third week of September, and the wind came straight down from the Jura. The scaffolding had been standing around Zoé's house since Monday. From up here, she could look down into her own skylight. There was her mattress. There was her cup. It looked like the habitat of some small, untidy animal.

"You're shivering," said Diane.

"I'm fine. It's only the wind."

She had put on the "Supercooled" shirt that morning, as a joke. It was less funny at eleven degrees. Her leather jacket was lying on her bed. She could see it from here, through the skylight, three meters below her feet.

Diane took off her own. It was a blazer of charcoal wool, heavy and soft, and still warm on the inside. She held it out so that Zoé only had to put her arms in. It was too long in the sleeves. Diane turned the cuffs up, once, twice, on the left and then on the right, and then she stood in front of her and did up the buttons, from the bottom to the top. She took her time over it, up there on the scaffolding, in front of everybody. The wool settled around Zoé's ribs. It smelled green and expensive.

It had stopped again, the noise. She was beginning to recognize the exact spot where it stopped.

"Better," said Diane. It was not a question.

There were three roofers up there with them. They had been having a break for a while. The biggest one was sitting on a stack of battens. He had heard that the wood fiber would have to be twenty-two centimeters, and he had an opinion on it.

"That's nonsense, though," he told Diane. "Sixteen is what everyone takes. I've been doing this for thirty years, madame."

Diane stood there in just her blouse, in the wind. She had on her polished boots, and there was not one hair out of place. She turned to face him. She raised one eyebrow.

"Twenty-two," she said.

And then she did nothing. That was the entire trick. Zoé watched very closely. Diane did not explain it, she did not smile, and she did not cross her arms. She looked at him with friendly interest and waited, as if she had the whole afternoon. The wind blew. A tarpaulin flapped. The big man looked at his sandwich, and then at his colleagues, who were looking at the lake.

"Twenty-two it is," he said, and got up.

"Thank you, Marc," said Diane warmly.

"How do you *do* that?" said Zoé, when they were back in the car.

"With men?" Diane pulled out into the traffic. She was in an excellent mood. "But that's quite easy. They're useful, when they're well trained, and they're easy to train. It's like with dogs."

"*Diane!*"

"I like dogs. They live in hierarchies. They need to know who's in charge, and if nobody tells them, they get nervous and start to bark. If you come in and you project it correctly, they find their place all by themselves. And then they're happy, and they'll carry anything you like."

"All of them?"

"All of them. They're all submissive, deep down. A few will challenge you, and that's the moment when you have to set them right. You do it once, and in a friendly way. After that it's easy." She stopped at the crosswalk for an elderly gentleman with a stick, and he raised his hat. She gave Zoé a look: *You see?*

Zoé thought about Pasquier. She thought about him with a ball in his mouth, and began to giggle, and could not stop until the roundabout.

"Say your sentence," said Diane. "Then stop. Don't explain. You always explain. You go on giving them reasons, and every reason is a place where they can hold on to you."

"But the reasons are the best part!"

"I know, darling," said Diane. "To me, too."

* * *

She forgot to give the blazer back. It took a certain amount of effort. Diane had reminded her of it with her eyes on the doorstep, and had then said nothing.

So the next morning, she wore it to CERN over a T-shirt that said *It works on my machine*. She had tried it with the combat skirt first. But the blazer lay over all those pockets as if she were smuggling potatoes, and it looked weird. At the back of the wardrobe she found another one, just as short, also canvas, but plain black, with no pockets and no straps and nothing to clip a carabiner to. She put on tights, because it was cool now, and because the jacket needed them. She put on the boots, because they were the boots. The blazer sat on top of it all like a roof. She left the cuffs turned up exactly as they were.

She took the bus. You could not ride in that skirt, and she was not going to squash the blazer into her leathers.

Nobody said anything. Why should they? It was a jacket. But at the entrance to building 31, there was a man from the database team whom she had been saying good morning to for five months without any success. He looked up from his phone, took a step back, and held the door open for her.

"Good morning," he said.

Zoé was so surprised that she nearly walked into the frame.

She thought about it all the way up in the elevator. Was it the jacket? It could be the jacket. But she had also walked in differently. She had not been thinking about her shoulders at all, because the jacket was doing that. And she had slept for seven hours. She had not done that since April. There were too many variables. You would have had to repeat it without the jacket, and she did not want to.

"Zoé," said Claire Morel, when she came past the open office door.

Zoé took two steps back.

Claire looked at her over her glasses. She did look at the blazer, but only briefly, the way you glance at the cover before you open the book.

"Are you all right?" she asked. She had asked the same thing in July. This time it sounded like a different question. "You look rested."

Zoé opened her mouth to say that she was fine. Then she noticed that it was true.

"Yes," she said, astonished. "I think I am."

# Chapter 7: Moving

The carpet was brown, and it had seen things.

"It has breakfast," said Monsieur Berthod. "I think. It says so on the sign."

The room was on the first floor of a motel beside the main road to Geneva. It had a bed, a television on a bracket, and a window. In front of the window, there was a wall. A truck went by outside, and the glass in the frame gave a gentle hum. It was the last week of September. Next Monday, her roof would come off.

"There's no kitchen," said Zoé.

"No," agreed Berthod sadly. He really was not a bad person. "But there's a microwave in the lobby."

She sat down on the bed. It gave way in the middle. She looked for the sockets; there were two, and one of them hung out of the wall by its wires. With an extension cord, that would do for the little computer and four sensors. The rest she could run on batteries. The cars would be interesting. You could probably count them by the vibration.

"I'll manage," she said.

He was so relieved that he shook her hand twice.

* * *

At the villa, breakfast was tea, rice, and furikake. It had always been that, and it would be that when the sun burned out.

The house stood just outside Nyon, above the lake, with white shutters and a pointed little tower at the corner. Her parents had bought it a long time ago and renovated it, and they had been right about everything. It was not a bad place at all. You only had to drive up to it, and you felt as if you had forgotten your homework.

"You look better," said her mother.

The kitchen was very bright. Behind the glass lay the garden, tidy and colorful, with the last dahlias in it. Her mother stood at the counter in her white blouse and her beige cardigan, with her gray hair in its bun, and poured the tea. She had her back very straight. Zoé had never seen her lean on anything. Her father sat on his stool in his shirtsleeves and ate his rice with chopsticks, faster and more neatly than any other Frenchman in the world.

"They're getting nine percent more luminosity than planned," he told his bowl.

"Eight," said her mother.

"Eight and a half."

Zoé sprinkled furikake on her rice, sesame and seaweed and those little crunchy yellow bits. She ate all of it, and her mother refilled the bowl without asking. It was good. It tasted of being eight years old. She was twenty-four, she ran half of CERN's storage from her laptop, and as soon as she sat on this stool, her feet did not reach the ground.

She had come here to ask them. It was only for two months. It was the obvious solution. There was the room with the pink walls, the desk at the window, the quiet, and somebody at seven o'clock who would want to know how it was going.

"I hear they're taking off your roof," said her mother.

"Yes. On Monday."

"Your room is ready, of course."

"Thank you, Maman."

"Have you been practicing?"

She meant the violin. She had been asking for twenty years, and she did not mean any harm by it. *Shoulders,* thought Zoé. *Elbow.* She had her elbow on the table. She took it off.

"Not so much lately," she said.

Her father looked up from his rice for the first time. "There's something different about you," he said. "Is that a new jacket?"

"It's borrowed." Her face grew warm. She could say it now. *It belongs to a woman. I'm with her. I'm very happy.* It was three short sentences, and they would not even be angry. They would be polite. They would put it on the table between the teapot and the furikake and look at it from all sides, and her mother would ask what the lady did for a living.

"I've already found something, actually," said Zoé. "For the two months. With a, with someone I know from work."

Her mother set down the teapot, exactly in the middle of its mat. She looked at her daughter for a little while.

"Then you're provided for," she said. "That's good."

* * *

"A *motel?*" said Diane.

"It has breakfast. Presumably."

"On the main road. The one with the brown carpet?"

"You know it?"

"I once had to condemn part of it." Diane stood at the window in her study with her arms crossed and looked out at the garden. She was silent for so long that Zoé began to fiddle with a paper clip.

"I had an idea," she said. "Weeks ago, really. I didn't say anything because I don't entirely trust it. Come with me."

At the end of the upstairs hall, behind Diane's bedroom and the bathroom, there was a door that Zoé had taken for a closet. It was a room. It had a sloping ceiling and a window onto the garden, a bed, a wardrobe, and a wide, empty desk. There were six sockets next to the desk. They were new. You could still see the plaster dust on the baseboard.

"It would be a very bad idea for you to live with me," said Diane. "I want you to know that I know that. We've been doing this for three weeks. I tell you when to sit down and what to eat. If I'm also the one who puts a roof over your head, then you can't get away from me anymore. And I'd like it too much. I've noticed that. So there are conditions." She held up a finger. "They're for me, not for you."

Zoé had sat down on the bed. It did not give way in the middle.

"Berthod pays for the room. It's a proper contract, and he's paying what the motel would have cost him. You're not my guest. You're a tenant, with a signature. Second. This room is yours until your apartment is finished, *whatever happens.* If we fight. If you've had enough of me. If I've had enough of you, or if I'm unbearable. It stays yours. And third." She stepped back over the threshold, out into the hall, and tapped on the open door with one knuckle. "Nobody comes in here without knocking. That goes for me as well. If you don't want to open, then you don't open."

She came back in, and laid a key on the desk, an ordinary flat door key. She took her hand away from it.

"You don't have to decide now," she said. "It's a big—"

"Yes," said Zoé.

"Zoé. Think about it for a day, at least."

"I have thought about it. I counted the sockets." She picked up the key. It was still warm. No one had ever thought so hard about how to make sure that she could leave. She would have signed anything. "Yes, please. Thank you. Yes."

There was a tiny pause. Diane looked at her like someone who has put her foot on a step and found it a little lower than expected.

"Good," she said then, and smiled.

* * *

Zoé's life fitted into eleven boxes, and seven of them were cables. And computer parts. And sensors, of course.

It was the first of October, and it was raining lightly. The van belonged to Marc, the roofer. Aoife had called him the day before, and as far as Zoé had been able to hear, the whole conversation had consisted of "Marc, my darling," and then a time. Now he was carrying the big screen up the seventeen steps as if it were a tray of eggs.

Aoife took two boxes at a time. She was wearing a black turtleneck and an olive skirt with a wide belt, and high-heeled boots, and she did not once look where she put her feet. She sang while she worked. She had a low, dark voice, and she did not seem to know that she was doing it.

"What's in this one? Is it the crown jewels?"

"Zigbee. Careful, it's sorted. They all have labels. The first two digits are the type, and then there's the room, and then—"

"There's a corner free over here," said Aoife, and set it down in the free corner.

She came up again with the violin case under her arm. She was carrying it differently from the boxes. She laid it on the bed and ran a thumb over the worn leather on the corner.

"You play?"

"Not anymore," said Zoé.

"Ah, that's a pity." Aoife looked at the case for a moment longer. "I sing," she said, as if it had something to do with it. Then she went back down to shout at Marc.

By evening, the room looked like something. Everything was blinking. Zoé had hung the big screen opposite the bed and arranged the sensors, and there was a new graph on the wall. It was as flat as a board. Twenty degrees, twenty degrees, twenty degrees. Nothing at all happened to the temperature in this house. She should have found that boring.

She turned the key in the lock, once, to hear what it sounded like. Then she turned it back, and left the door open.

* * *

It was only a drawer.

It was the second one from the top, to the left of the stove, and whoever had put it together had not been thinking of anyone else who might one day need a whisk. On Tuesday evening, Zoé took everything out and put it back in again. The big things were at the back now and the small ones at the front. The spices from the shelf above it were in alphabetical order. It took twenty minutes. She was proud of it. She lived here, so she wanted to be useful.

On Wednesday evening, the drawer looked the way it had before. *Cinnamon* was next to *paprika.*

"I couldn't find the ladle," said Aoife. She was standing at the stove with her sleeves rolled up. On Wednesdays she always cooked upstairs. She had done so for years. Afterwards she usually stayed, and at breakfast on Thursdays there were three of them, and that worked perfectly well. "So I put it back, love. I hope you don't mind."

"Not at all," said Zoé. "It was only that the ladle is used less often than the spoons. Statistically."

"Is that so."

"If you put it at the back, you save about four seconds each time."

"Four whole seconds," said Aoife. "And what would I do with them all?"

They smiled at each other with all their teeth. The stew bubbled. Aoife tasted it, added salt without measuring it, and filled a bowl to the brim. She pushed it across to Zoé, and she looked at the wrist that reached for it, and opened her mouth.

She closed it again.

"What?" said Zoé.

"Nothing. Eat while it's hot."

Diane appeared in the doorway. She had a glass in her hand. She looked at Aoife. She looked at Zoé, and at the open drawer between them. Then she said that she had left something downstairs, and she went away again, very quietly, for quite a long time.

* * *

"Arms," said Diane.

Zoé held out her arms, and a sleeve slid over each of them. It was a white blouse, and the cotton was so fine that it was cool. It was twenty past seven on a Monday morning in Diane's bedroom, and there was a long mirror.

Diane did up the buttons. She began at the bottom. After each one, she stroked the fabric flat with the back of her fingers before she went on to the next. There were nine of them. By the fourth, Zoé had closed her eyes. The skirt was dark blue, and it was narrow and ended at the knee. It had a lining that whispered when it was pulled up over her tights. Diane closed the zipper at the back and laid both hands on Zoé's hips, and turned her around to the mirror.

"Look," she said.

A young woman was standing there. She looked like someone who had an assistant. You could tell that she had important things to say, and that she would say them only once. Zoé raised a hand, and the woman raised hers.

"I look like I own a building."

"You look like you know which one is about to collapse." Diane stood behind her, with her chin just above Zoé's hair. In the mirror, her eyes were a warm brown, with a little gold in it. "And you do. I haven't changed anything. I've just written it on the outside."

They had discussed the boots. The boots stayed on.

It was the first meeting in three months in which no one looked at her chest. She said that the retries had to be spread out *at random,* and that three seconds for everyone was as bad as nothing at all, and a woman from the network team said, "Sorry, could you say that again? What does random do?" They were all looking at her. They were *listening.* Pasquier interrupted her only once.

It was wonderful. She floated down the corridor afterwards.

It was only at her desk that she got angry. She had said exactly the same thing in July. She had said it word for word, with a better graph. The only thing that was new was nine buttons.

* * *

It turned out that she was good at waiting. She was better than good. She was gifted.

"Hands up," said Diane. "Above your head. Cross them. And leave them there."

There was nothing to hold them. There were no cuffs, there was no rope, and Diane was not even touching them. It was only that she had said so. Zoé lay naked on the big white bed with her wrists crossed on the pillow, and Diane sat between her legs, fully dressed, in a gray silk blouse with the sleeves turned up. That was unfair. It was so unfair that Zoé was dripping onto the sheet.

"Eyes on me."

She had been at it for half an hour, or for a week. She had started with her fingers, had stroked them lightly up and down, just along the edge, until Zoé's hips were chasing them. She had used her mouth. She had licked her pussy with a broad, soft, unhurried tongue, and sucked on her clit until Zoé's thighs began to tremble, and then she had lifted her head and wiped her chin with the back of her hand.

"No," she had said. "Not yet."

That had been the third time. Now she pushed two fingers into her again, crooked them, and found the spot, and Zoé threw back her head.

"Eyes."

She looked. It was the most difficult thing of all, to look at her while it was climbing, up and up. Everything in her pulled itself together around those two fingers. Her hands were clinging to each other on the pillow. It would have been so easy to use them.

"Please," she said. "Please may I? Please, Diane, I'm, I'm really very close, I'd be so grateful—"

"I can feel how close you are."

"*Please.*"

"You ask so nicely," said Diane, and took her hand away.

Zoé wailed. Her whole body arched up into the empty air. She was panting, there was a drop of sweat in her ear, and everything between her legs was throbbing, swollen, and furious. She did not move her hands by so much as a centimeter. And underneath it, right at the bottom of all this want, she was as clear and calm as the lake at five in the morning. She was grinning. She could not help it. She must have looked completely insane.

"Look at you," said Diane softly. She sounded almost awed. "You *love* it."

"Yes," whispered Zoé. "I hate it. Yes."

"One more time, then. For me."

"Yes. For you. Yes."

The one after that was the fifth. By then, she had stopped saying real words. Diane lay down beside her at last, silk against bare skin, took her nipple between her teeth, and pushed three fingers into her. "Now," she said against her tit. "Come on. Now, Zoé," and it broke over her in one endless, shaking rush, and went on and on, and she heard herself scream, and she *still* had her hands above her head, crossed, just where she had been told to leave them.

"You can let go now," said Diane, after a while. She undid the hands, finger by finger, and rubbed the wrists. She kissed the insides. "My God. My good girl. Where did you learn that?"

It was only a manner of speaking. Zoé lay with her head on the silk and her eyes closed and shone from within. Where had she learned it? She had always been able to do it. You wanted something, and you did not take it. You wanted it even more, and you still did not take it, and at some point the wanting itself became quite light and clean, and carried you.

"Come on," said Diane, and kissed her hair. "There's risotto. That's the one thing I'll never make you wait for."

* * *

The first half of October was perfect.

Zoé made her bed so well that you could have bounced a coin on it. She was never late. She ate what was put in front of her, when it was put in front of her. She put on what was laid out for her. She learned that Diane liked her coffee at ten to seven, black, in the blue cup, and there it was, at ten to seven. If Diane raised an eyebrow, it was already done. Once, Diane had said in passing that she liked it when Zoé's hair was tucked behind her ear, and since then it had been behind her ear.

She had not been this good at anything since ballet.

On the second Saturday, she sold the Honda.

That was her own idea. Diane decided nothing that had to do with money, and she had been strict about it. She had only driven Zoé to work all week without a word. But you could not ride a motorbike in a narrow skirt, and you could not turn up for a meeting in leathers with a blouse in your bag. So Zoé had made a table. The Honda went to a girl of nineteen who stood on the toes of one boot at the curb. Zoé did not ask her whether it was for her boyfriend. She watched her ride off, blue and white, as far as the corner, and had to swallow.

The car was a Peugeot, an e-208, two years old, small and very yellow, and it was fully electric.

"Are you sure?" said Diane. She was standing in the yard and looked worried. "You loved that thing."

"I did. But this one charges from your roof! And it has an *interface.* It sends me its battery level every minute." There was already a new line on the big screen. "And it's got a heater. For the bottom."

She had kept the leathers. They hung at the very back of the wardrobe, and they still smelled a bit of July.

"You know," said Diane, "it's been two weeks now." It was Sunday evening. They were doing the dishes. Diane washed and Zoé dried, and the radio was playing something with a clarinet. "Two weeks, and you haven't said no to me one single time."

It was like being handed a medal. Zoé beamed at her over the plate.

"No," she said proudly. "I haven't, have I?"

Diane smiled back. It came a bit late. She held a glass under the water for a long time, turning it this way and that way, although it was clean.

"I'm in Lausanne from Tuesday to Thursday," she said. "I was wondering what you eat when I'm not here."

"Oh, this and that."

"Yes. That's what I thought." She set the glass on the rack. She had that small crease between her eyebrows that she got when a calculation did not come out right. Then it smoothed over. "I've had an idea," said Diane.

# Chapter 8: Diary

It was a beautiful notebook.

It was bound in dark green linen. The paper was thick and cream-colored, and there was a ribbon to mark the page. Diane had wrapped it in tissue. She must have gone all the way to the good stationery shop in Geneva for it.

"It's only for you and me," she said. They were sitting on the gray sofa. She had her feet tucked up under her, and she was as pleased as a child on Christmas Eve. "I thought about it, and then I thought, why don't I do it the way I always do it? On every site, I have a daily report. What was done, and when, and what was missing. It isn't because I don't trust people. It's because it keeps me calm. So I thought, you write down what you ate, and when. Two lines, no more than that. And on Sundays I'll read it. Then I know that you're all right, even when I'm in Lausanne." She laid her hand on Zoé's knee. "Would that be all right with you?"

She had asked. You had to give her that.

Zoé had opened the notebook.

Her hands knew it before she did. They had already begun to divide up the page. The time would go on the left, in a narrow column. Then what it was. Then how much of it. And on the right there would be a wider column, for what one ought to have done instead.

The other one had been blue.

It was cold in the room, all of a sudden. She could feel each of her fingers. *Say it,* she thought. It would not take long. *I can't do that one. Give me something else.* They even had a rule for it. It was the only rule that really mattered.

Diane was watching her with her eyes shining. She had thought of this for Zoé. She had driven into the city for it.

"Of course," said Zoé. "It's beautiful. Thank you."

That night she lay in her own bed, in her own room, and looked at the door. The key was on the inside. The graph on the wall was as flat as a board, and the notebook lay on the desk. She had turned it over, so that she could not see the ribbon.

* * *

She did try. She tried it for one day.

At breakfast she wrote: *Porridge. Apple.* It was perfectly easy. At eleven, she thought about the porridge. At lunch she stood in the canteen with a tray in her hand and looked at the lasagna, and she was not wondering whether she wanted it. She was wondering how it would look on the page. By four, she had a second column in her head. By evening, she was sitting at her desk with the pen, and something in her had begun to add up. It was fast, tidy, and very cold. It was good at this. It had not forgotten a single thing. *Well,* it said, in Zoé's own voice, in the friendliest way. *That wasn't so bad. We can do better tomorrow.*

And the terrible thing was that it felt good. It felt like coming home.

She tore out the page. She tore it into small pieces and flushed them down the toilet, and she sat on the edge of the bathtub for a while with her hands between her knees.

So it could not be the truth. The truth was how it had started.

But nobody had said anything about fiction.

*Tuesday,* wrote Zoé, on the next page, in a slightly rounder handwriting. *Muesli with banana. 12:30, lentil salad and a roll. 16:00, an apple. In the evening, omelet with cheese.* She read it over. It was very convincing. You wanted to be friends with this person. She had a good relationship with lentils. She was never in a hurry, and at four o'clock she had an apple, every day, as if there were nothing to it.

It was quite safe, because there was not one word of truth in it. The cold thing took a brief look and lost interest. There was nothing here to add up.

It was a good solution, really. Zoé was proud of it. She only had to remember to write it.

She did not always remember the other part, the eating. There was so much going on. The storage service was down on Wednesday and again on the Monday after, for most of the day, and she sat at her desk in her white blouse with her hair behind her ear and typed. At some point it was dark. People thought she was in top form.

*What do you call a fake noodle?* she posted on Wednesday. *An impasta.*

*I'm reading a book about pasta. I'm on the penne-ultimate chapter.*

*My server is like a soufflé. Everybody has to walk on tiptoe, and if you open the door, it's over.*

There were three hundred hearts. She had never been so funny.

*Wednesday,* she wrote in the evening. *Cooked at home, leek quiche. 19:30.*

* * *

It was the last Sunday of October. The clocks had been turned back, and it was dark at half past five.

Diane was sitting at her drawing board, under the lamp. Zoé could see her from the kitchen, where she was scrubbing a pan that was already clean. She saw her back and the braids. She saw her put on her glasses and open the green notebook at the ribbon. It was the first time. The Sunday before, a cellar in Gex had been under water, and Diane had not come home until midnight.

Diane turned a page. She turned the next one. She went about it at the speed at which she read everything else, and it was not fast and it was not slow. She got to the end. She went back a few pages and laid her finger on a line.

Then she did not move anymore.

It occurred to Zoé that Diane had been reading site reports for ten years.

What did a real one look like? There would be coffee on it. There would be a day missing, and at some point it would say, *sorry, forgot, something with cheese.* Nobody who was telling the truth ever wrote *16:00, an apple* twelve times in a row. It was too good. It was just as with the graphs. If the data had no noise in it, somebody had made it up.

And the leek quiche. That was the Wednesday when Diane had come back from Lausanne a day early. She had mentioned it at breakfast. Aoife had been in bed with a cold. There had not been any stew, and Diane had eaten a piece of bread, standing up, alone in this kitchen.

*Nobody had been in this kitchen.*

The pan slid into the water. Zoé dried her hands. Her heart was beating in her throat. She walked down the hall, not too fast, and into her room, and closed the door. She sat down on the bed with her back very straight and her hands on her knees, and waited to be called.

She was not called.

There were steps in the hall. They stopped outside. It took a while.

Then somebody knocked.

"Come in," said Zoé.

Diane had the notebook in her hand. She put it down on the desk, in the middle between them. She took the chair and not the bed. She had not switched on the light, and so there was just the big screen with its flat line, and a bit of lamplight from the hall.

"I'm not angry," she said. "I was, for about two minutes. Then I got scared. Is any of it true?"

*Now,* thought Zoé.

"The muesli," she said. "Twice."

Diane nodded slowly. She did not say anything. She folded her hands in her lap, and it was the same thing that she did with men on scaffolding, but it was quite different, because it was not a trick. She simply had time.

Zoé looked at the wall. It would not come out as a story. She tried it, and there was no beginning to it. But she had written hundreds of incident reports. You could write one of those about anything.

"There was an incident," she said. "It's closed. It was a long time ago. I did ballet, and I was good at it. There was a teacher, Madame Veretennikova, and she wanted me to be thin. And there was a trainer, and he wanted me to put on muscle. They were both right. You couldn't have both, though, so I tried to have both. I optimized. It got out of control rather quickly." She heard how level her voice was. "So, anorexia. The proper kind, with everything that goes with it. With stuffing myself, and getting rid of it again. I knew exactly what it was. I'd read all the papers. I could have given a talk about it. It didn't make the slightest difference. I kept a log of it, every day, in a notebook. It was blue. I think I still have the data."

Diane had put her hand over her mouth.

"Then she threw me out. I'd got the wrong figure. After that there was no reason for it anymore, and so I repaired it. By myself. It's not a very pretty repair, but it holds. It's *held* for years. I just forget sometimes. If there's a lot going on, I don't notice that I'm hungry, there's no signal. That's all it is. I'm not ill." She swallowed. "I tried to do it properly for one day. The diary. It came straight back. It was so *pleased* to see me. So I thought it would be better if I made it up."

There. That was all of it. She had never said it aloud before, not one sentence of it, to anyone.

She noticed that she had been sitting in first position the whole time, heels together, toes turned out. She waited. She knew what came next. It would be very kindly said.

"You recognized it," said Diane at last. Her voice sounded as if it had been folded up very small. "When I gave it to you. On the sofa."

"Yes. Straight away."

"You *knew* that it was... Zoé, why didn't you say so?"

It was a strange question. Zoé turned it around, to see whether there was something on the back of it. She really wanted to give a good answer.

"You asked me to," she said.

It was very quiet.

She had never seen anyone go white before. You read about it, but it really happened. It began around the mouth. Diane was looking at Zoé's hands. They were lying on her knees, side by side, nice and neat, exactly where she had put them. She looked at them as if she had seen them somewhere else, crossed on a pillow, not moving, however much she did. *Where did you learn that?* She was going back. Zoé could see her doing it. She was going back through all of them, one after the other. The blue cup, the hair behind the ear, *may I* and *yes* and *yes, please.* She was picking up every single yes and turning it over.

"Two weeks," said Diane tonelessly. "Two weeks, and not a single no. And I was *proud* of it."

"I thought that was good."

"I know you did."

She got up. Now, thought Zoé. She stood up too, because one stood up for that.

But Diane was not going to the door. She came one step closer and stopped in front of her, with her arms hanging down. There was nothing upright about her at all.

"I got this wrong," she said. "I'm sorry, Zoé. It's over, you'll never have to do that again. I'm so sorry."

The words went in, and there was nowhere to put them. Zoé looked for the right box. There had been Madame Veretennikova. There had been the trainer, and her mother, and a doctor once. They had all had opinions about her body. They had measured it, corrected it, and shaken their heads over it. No one had ever stood in front of her and said *sorry.* There was no box.

Something was running down her face. She let it.

"What should happen to it?" asked Diane. She meant the notebook. "I can burn it. I would very much like to burn it. But it's yours."

Zoé wiped her nose on the sleeve of the fine white blouse. She looked at the green linen. It was not the notebook's fault.

"It's good paper," she said. "I could use it for circuit diagrams."

Diane made a noise that was half a laugh. Then she was sitting on the bed after all, and Zoé was sitting next to her, and there was an arm around her, and she put her head where it belonged. They sat there. The line on the wall was flat. In the kitchen, the tap was dripping.

"It's not the control," said Zoé, into the gray silk. She had to get this right. It was important. "Please don't think that it's the control. That helps me. I can't repair it from the inside, do you see? It's me that's broken, and it's me that would have to fix it, with the same head. I need somebody on the outside. I like it when it's you. Only not like *that.*"

Diane did not move for a moment. Then she held Zoé by the shoulders, a little way off, and looked at her.

"Do you know what that was?"

"What?"

"*Only not like that.* That was very nearly a no."

* * *

"Say no to me," said Diane.

It was past nine. They had moved to the kitchen, because Diane had decided that nobody would discuss anything else until they had both eaten, and had then immediately turned around and asked, "Is that all right?"

"No to what?"

"Anything. We're practicing."

Zoé thought about it. "I don't have anything to say no *to.*"

"Fine. I'll make you some tripe."

"Oh," said Zoé. "That's really kind. But you don't have to go to any trouble because of me, and I'm honestly not all that—"

"No."

"What do you mean, no?"

"You're supposed to say no. Just *no.* Without a *but,* and without a thank-you. Again." Diane folded her arms. "Tripe. In white sauce. With the fringes."

"I, um. I don't think I'd be the right person for—"

"There's a second helping."

"Maybe *tomorrow* would be—"

"I'll put it in your lunch box. Aoife will write your name on it."

"I'd rather—"

"*Tripe,* Zoé! In *aspic!* It's *wobbling!*"

"NO!" shouted Zoé.

It rang from the beams. A glass on the shelf hummed.

They stared at each other. Zoé had both hands over her mouth. Nothing had happened. The ceiling was still up. Diane was standing next to the stove with an egg in each hand, and slowly, a grin was spreading over her face, broad and delighted, like someone who has just seen a machine start after days of work.

"Again," she said.

"No."

"Calf's head?"

"*No!*" It was getting easier. It was actually great fun. "No! No calf's head! And no, I don't want to have my hair behind my ear all the time, it *tickles!*"

"You should have told me!"

"I'm telling you *now!*"

And then she had to laugh so hard that she needed to hold on to the counter, and Diane put down the eggs in order not to drop them, and at some point they were sitting on the kitchen floor, leaning against the drawers, and wiping their eyes. Diane took Zoé's hand, turned it over, and kissed the palm.

"That's what I need," she said quietly. "I can't do anything with a yes if you haven't got a no. It isn't worth anything. From now on, if you say yes too quickly, I'm going to ask you again. It'll be very annoying."

"Yes," said Zoé.

Diane raised an eyebrow.

Zoé thought it over, properly this time, with everything that belonged to it.

"Yes," she said.

They made an omelet. It had cheese in it. They ate it together, from one pan, with two forks, and nobody wrote it down.

* * *

A few nights later, it was raining on the skylight in Diane's bedroom. It was long past midnight. They ought to have been asleep. They had been busy, and now they were lying there warm and sticky, all arms and legs, and could not find the end of the evening.

They had gone about it carefully since that Sunday. Diane asked her twice now. It really was annoying. It was also very nice, being asked.

Zoé was lying on her back. Diane had her head propped on one hand. Her other hand lay on Zoé's left tit, just lay there, heavy and content, like a cat that has found its spot. Zoé squinted down at herself. There they were. They were not enormous, but they were very definitely present. There was no way to dance the dying swan with them. They got everywhere before the rest of her.

"You know," she said thoughtfully, "in a way, these girls saved my life."

Diane laughed. It was her deep, surprised laugh, and the whole bed shook with it.

And then it stopped.

Zoé heard it stop. She rolled her head to the side. In the half dark, Diane was looking down at her own hand, and at what was under it.

"She threw you out because of these," said Diane.

"Yes! That's what I'm saying." It had come to her in the shower a long time ago, and she had always thought that it was a really good one. It was a shame that she had never been able to tell it to anyone. "I'd never have left on my own. I loved it. I would have danced until I dropped, and I wasn't very far off. And then these two just showed up, without an appointment, and said, sorry, that's it. Nobody had asked them. I was so angry with them! I didn't speak to them for a year." She patted the right one, which was lying around unattended. "Best thing that ever happened to me."

Diane did not say anything. She bent down. She kissed the left one, very seriously, just above the nipple. "Thank you," she said to it. Then she leaned across and kissed the right one. "And thank *you.*"

"You're *talking* to them."

"I'm introducing myself. It's overdue."

And now it was Zoé who was laughing. She laughed until she hiccupped, and somewhere on the way it tipped over, and her eyes were running, and it was both at once, and it did not matter at all. Diane held on to her. She rested her cheek there, between the two of them, and listened to what was knocking underneath.

"I'm going to have to be careful with your jokes," she said after a while.

"Why?"

"There's always something inside them," said Diane.

# Chapter 9: Puns

*Lettuce pray for the storage cluster,* wrote Zoé at ten to four.

It had been down since noon. It was the first week of November, and outside the windows of building 31, the day was the color of dishwater. Inside, there were eight people in the chat, and all of them were typing at the same time. Zoé had three terminals open. She was wearing a light blue shirt with the sleeves turned up, and a short pleated skirt, black, with a plaid of red and fine gold threads that glittered if you moved. Diane had fallen in love with it in a shop window. Zoé had put the boots with it herself.

*This outage is nacho problem,* she wrote at five to four. *It is, however, my problem.*

The hearts came rattling in. Somebody asked in the chat whether they could restart the third node. "*No!*" said Zoé aloud, rather sharply, and the colleague across from her pulled in his head. Idiots, all of them. Her head was pounding. But she was in top form! She could see everything quite clearly, a bit too clearly around the edges, and it was all incredibly funny.

*Physicists have been waiting for four hours. I told them good things come to those who weight. Then I showed them the pasta.*

*If life gives you melons, you may be dyslexic.*

Her phone buzzed. It was not a heart.

*When did you last eat?* asked Diane.

Zoé had already typed *I'm f*. She looked at the *f.* Then she looked at the clock at the top of the screen. It said 16:31. She counted back. Lunch had been... no. That had been when the second node went. Breakfast. Breakfast had been a coffee, because she had been called before the porridge.

She deleted the *f.*

*oh,* she wrote.

*In your bag,* wrote Diane. *If I know Aoife.*

Zoé pulled up the olive canvas bag from under the desk. Between the charger and the screwdrivers, there lay a banana. Somebody had written *Z* on it, in ballpoint pen.

She ate it standing up. It was a perfectly ordinary banana. She restarted the third node, because the colleague had been right, as a matter of fact. After ten minutes, the pounding was only a tapping. After twenty minutes, she leaned across the desk.

"I'm sorry about before," she said. "I was awful."

"It's all right," he said cautiously. "I liked the thing with the pasta."

She read it over again. *Good things come to those who weight.* It was not actually all that good.

* * *

"It's a perfect match!"

Diane looked up from her book. She was lying on the gray sofa with her feet under her. At home, when nobody was coming, she wore a white shirt under a plaid pinafore dress, and black tights without shoes, and she looked like the head girl at a school for spies. There was a coffee on the side table. The book was *The Stones of Venice,* and she had been reading it since the summer.

"What is?" she asked.

Zoé put the laptop on top of John Ruskin. Her coat was still on.

"You asked me how you knew. I mean, *I* asked how you knew. And you said that it was the jokes, and that I'd done the same thing last month, and that it's always food. And I thought, that can't be right, because then I'd know about it. So I checked it." She dropped to her knees in front of the sofa and pointed. "These are my posts. All of them, for two years. I sorted them. The green ones are normal. The red ones are *puns.* And underneath, that's when I ate. I got that from the canteen receipts, and my lunch orders, and the fridge door. It's not exact, but it's good enough. And now look. Look *there!*"

Diane put on her glasses.

It was very easy to see. Wherever there was a gap at the bottom, there was a red cloud at the top. The longer the gap, the thicker the cloud. After six hours without food, there was one. After nine hours, it was a flock.

"I lay awake over that heart rate for a night," said Zoé. "And this has been on the internet the entire time, publicly! I don't feel it when I'm hungry. I told you that. There's no signal. I've been looking for that signal for *ten years.* And there it is. It isn't in my stomach, it's in my *timeline.*" She was almost shouting. "Diane! I have an *error message!* I've always had one! It even has a sense of humor! And nobody told me!"

"I suppose that everyone else just thought you were funny," said Diane.

"I *am* funny."

"You're much funnier when you've eaten." She closed the laptop gently, and took back her Ruskin. She laid her finger in it instead of the ribbon, and looked at Zoé. In the lamplight, her eyes were brown and full of small gold lights. "I follow you because you make me laugh. I've been doing that since August. And after the notebook I thought, very well, I'm not allowed to ask you, and I'm not allowed to count. Then I'll simply have to pay attention. That's what one ought to do anyway."

Zoé sat back on her heels. It was so simple. Diane had not been keeping watch on her. She had been *reading* her.

"I could write an alarm," she said. "A little script. If there's a pun, it checks when the last meal was, and then it sends you a—"

"No," said Diane.

"But it would be quite easy."

"I'm sure. But then your script would be paying attention, and I'd only be getting messages. I like doing it myself."

So they made it a rule, a proper one, and this time they made it together. If you were being punny, you ate something. It should be something real, an apple or a banana, whatever was there. Then you checked after ten minutes, and again after twenty. Or you looked at the clock and asked yourself if there was a meal missing. That was all. It did not have to be written down, it did not have to be shown to anyone, and nobody was graded.

"And no garbage calories," said Diane, and raised a finger. She was smiling. She had been saying it for months.

Zoé smiled too. Then she stopped.

It would have been easy to let it go by. She had done so every time so far. *It was only a word.* She was still wearing her coat. She undid the top button.

"I have to tell you something about that," she said. "It's not bad. I mean, it is bad, but it's a long time ago. It's from back then. The garbage. That was my word for the stuff that I, you know. Before I got rid of it again. Crisps. Fraises Tagada. The cheap things, in big bags. It had to be garbage, because it was going to be thrown away."

The smile had disappeared from Diane's face. "And I've been saying that since *August.*"

"You couldn't have known."

"I said it at the *bank.* I thought it was charming! I'll never say it again, I'm so—"

"No," said Zoé.

It had simply come out. She had not practiced it, and there was no tripe anywhere in sight. They were both a bit surprised.

"No," she said again. "Go on saying it, please. It's my word. For a long time it was only in there with *that,* and now it's in there with the bank as well, and with the façade in Annemasse. That's much better." She thought about it for a moment. "And it's funnier when you say it."

Diane took off her glasses. She did not trust her voice, by the look of it. After a while she said, "What about chocolate?"

"Proper chocolate isn't garbage! Are you *mad?*"

"A croissant?"

"Never. But you'd be better off with an apple."

"I see," said Diane. "I believe that I've understood the system." And she reached past Zoé to the fruit bowl.

* * *

"Hand," said Diane.

It was a quarter to eight, and there was frost on the windshield of the little yellow Peugeot. They were standing in the hallway. Zoé held out her hand, and Diane drew a black glove over it. It was made of leather, thin and supple, and it fitted as if it had been painted on. She smoothed it down over each finger, one after the other, right into the corners, and closed the little button at the wrist. She did it as attentively as other things. Zoé's knees went slightly soft.

"Gloves elevate everything," said Diane. "Other hand."

"I'm only going to a meeting."

"Exactly." The second button closed. "You have your sentence?"

"The first wait has to be random, and it has to get longer each time. And the service has to turn clients away before it's full."

"That's two."

"They belong *together!*"

"Then say them together. And then?"

"Then I stop."

"And what do you do when it goes quiet?"

"Nothing," said Zoé glumly.

"He'll fill it. They can't stand it. Let him." Diane kissed her on the tip of the nose. "Have fun."

It was the same room as in July, with the same table. The blinds were up now, and behind them it was sleeting. The storage service had gone down five times since September. Nobody was laughing about it anymore.

Zoé said her two sentences.

"Yes, well, now," said Pasquier, and leaned back in his chair until it creaked. "You have to look at that in the wider context, of course. I've been through this a number of times, and my experience is that when you start to—"

She did not talk faster. She did not say *but.* She looked at him with friendly interest. Then she took hold of the tip of her left middle finger and began to pull off her glove. She took it slowly, one finger at a time. She laid it on the table and straightened it. Then she started on the right one.

"—that is, with legacy clients, one can't simply," said Pasquier. He was looking at the glove. Everyone was looking at the glove. "I mean, one *could.* But there are, there's a..."

She laid the second glove on top of the first. She folded her hands. She waited.

God, that was long. She could hear the sleet. The sentence with the reasons was already sitting on her tongue, and it was such a good one, with a wonderful example in it. She bit down on it.

"The first wait is random," she said, word for word as before, "and it gets longer each time. And the service turns clients away before it's full."

Nobody moved. Pasquier cleared his throat. He sat up. The chair gave a small squeak.

"She may have a point there," he said.

At the head of the table, Claire Morel had discovered something extraordinarily interesting in her notes. She held the page up very close to her face. Her shoulders were shaking a little.

It was delicious. It was like biting into a peach. It was also outrageous, really, when you came to think about it. She had been right since the *twelfth of July,* and what it had taken was a pair of gloves.

"Henrik?" said Claire, when she had got herself under control again. "It's your service. What do you think?"

And that was that. Without Henrik Lund, nothing would happen. Zoé turned toward him. He had fair, thin hair and a gray sweater, and his face was lit from below by his screen. She looked at him with friendly interest.

She waited.

She waited for a really long time. A radiator knocked. Somebody shifted in their seat. It would have been unbearable for anyone. It would have made Marc the roofer confess to murder. Henrik scrolled. He was not resisting. He was not even ignoring her. He just did not notice that there was a silence, in the way that you would not notice if somebody were holding up a sign behind you.

"Hm?" he said eventually. "Sorry. Is it finished?"

* * *

"You should have waited longer," said Diane that evening.

"I'd still be sitting there."

"They all give in sooner or later."

"He didn't notice that there was anything to give in to!" Zoé was lying on the rug with her feet up on the sofa, and was turning it over in her mind. "I don't think he's got a place in the hierarchy, Diane. I don't think he knows that there *is* one. He isn't a dog."

"What is he, then?"

She thought of the pale face in the light of the screen. He was not unfriendly. He was only somewhere else, and he was perfectly happy there. You could call him, but he would only come if it was his own idea.

"I think he's a cat," said Zoé.

Diane was silent. You could see that her entire theory was being inspected for cracks.

"I'm not good with cats," she admitted.

* * *

It lay on the cream-colored chaise longue, on its tissue paper, and Zoé circled it like a piece of equipment that had just been delivered.

It was the third Saturday in November. They had had duck, with red cabbage, and a baked pear with honey. In the library, a fire was burning, and it made the spines of the books glow, red and green and gold. Above the mantelpiece, the old mirror showed the entire room a second time, only a bit softer.

She had asked for it. Aoife had one, black lace with a lot of straps. She put it on for Diane now and then, because it turned Diane into a puddle, and because she liked to be looked at. "It's just a bit of fun, love," Aoife had said. Zoé had nodded. She had been thinking about it for a week.

This one was plain. It was made of black satin, with narrow steel bones, and there were hooks in the front and laces in the back. She picked it up. It was heavier than you would think. She turned it over and looked at the gap between the two rows of eyelets.

"How far does it close?" she asked.

She had said it quite casually. She even thought that it *was* casual.

"Why do you ask?" said Diane.

"Just technically. You could adjust it, couldn't you? A bit more every week. It would be so practical." She ran her thumb along the row of eyelets. There was something in her voice that was a touch too bright. "I'd have a figure, and I wouldn't have to count anything. It would just be—"

She heard it.

It was too late to put it back.

Diane did not say anything for a moment. She took the corset out of her hands and laid it back on the tissue paper. She sat down next to it and patted the free spot on her other side.

"I love corsets," she said. "I'd love to see you in this one. I've been thinking about it since Tuesday, and I've drawn a staircase that leads into a wall. But not for that." She said it without any sharpness. "So I'd like to have three rules. You eat first."

"We did."

"We did. I do the laces. Only me, never you. And nobody measures. Not your waist, and not the gap. Not today and not in a year. There's no *further.* There's only, how is it now." She tilted her head. "Can you live with that? Take your time."

Zoé took her time. Some small cold creature inside her was extremely disappointed. That was actually the best argument there could be.

"Yes," she said.

She stood in front of the fireplace with her hands on the mantelpiece. She had nothing on but her black tights. The fire was warm on her stomach, and Diane was warm behind her. The satin was cold as it was laid around her, and she gasped. The hooks at the front clicked shut, seven of them. And then Diane began at the back.

She started at the top. She pulled the laces tight, one crossing at a time, down to the middle. Then she did the same from the bottom up. In the middle, everything that was left over came out in two long loops, like the ears of a rabbit, and Diane took hold of the ears. She did not yank. It was a steady, quiet pull, and with every one, Zoé was held a little more firmly. It went around her like two hands. Then it was like four. It lifted her tits and brought her ribs together, and there was a place just above her hips where it fitted into her as though somebody had known her.

She waited for it. It had to come now, the cold thing, the tidy one. *Well, there you are. Look how much there still is.*

It did not come.

Instead, something else happened. Her shoulders dropped. They just dropped. Her back was straight, perfectly straight, and *she was not doing it.* She tried it out. She let go, all the way down, in all the places that she normally held on to from morning till night, and she stayed upright. Something else was doing it for her. She could lean on it.

"Oh," said Zoé.

"Too tight?"

"No. No, it's..." She had to look for it. "There's somebody there. In my head, at the back. Always. She looks at me. At how I'm standing, and what I look like, whether my stomach's in. She only ever says one word. *Shoulders. Chin.* She does it at night, too. I've never told anyone about her."

The laces were still. "Is it that teacher?"

"No. Not for a long time now. It sounds like me."

She felt Diane's breath on the back of her neck. A hand lay down flat between her shoulder blades, on the bare skin above the satin.

"And where is she now?" asked Diane softly.

Zoé closed her eyes and listened. The fire crackled. She went through all the rooms, right to the back, where the light was always on.

"She's in there," she said, surprised, and laid her hand on the front of the corset, on the steel. "She's in the bones. And in the laces. And *you've* got the laces." Her voice had become quite small. "There's nothing left for her to do. I think she's gone to sleep."

Diane did not answer. She put her forehead against the back of Zoé's head, just for a moment. Then she took up the laces again, very carefully, as if someone really were asleep.

It was so quiet inside her. She would have given anything for it. She would have given more.

"Tighter," said Zoé.

The laces did not move.

"Which kind?" said Diane.

"What?"

"There's the kind that you want. And there's the kind that you think you ought to want. Which one is it?"

Zoé opened her mouth, and shut it again. That was not a trick question. It was a really good one. She went and looked. It was unfamiliar, like putting your hand into a coat pocket that you had always thought was sewn shut. There was something in it. It was cold and tidy, and it was pretending to be asleep.

"The second kind," she said, astonished.

"Good," said Diane, and there was so much warmth in it that Zoé felt it down to her knees. She did not pull. She tied off the ears just where they were. Then she threaded what was left of them down through the laces and tucked it under the lower hem, until it all lay flat and even. Diane did not leave loose ends.

They stood there. The fire settled. Then, after a while, Zoé moved her hips a little and felt how it held her, and this time it came from quite a different place. It was hot, and it was lower down.

"Now," she said. "Just a tiny bit. The first kind."

In the mirror, Diane's eyes had turned very green. She drew the long loops out again, undid the bow, wrapped them around her fists, and pulled.

"Don't look away," said Diane into her ear.

She was standing right behind Zoé. She had put on her gloves, the long black ones. One hand lay flat on the front of the corset, and the other one moved up over the satin, over the edge, and closed around Zoé's breast. In the old, cloudy mirror, it looked like a painting. It was black leather on white skin. The thumb brushed over the nipple, and Zoé saw herself open her mouth.

"What do you see?"

*Stomach,* she would normally have said now. *Arms.* She waited for it, and there was nobody there. So she had to look for herself. There was a woman with a red face, and with blue in her hair. Somebody was holding on to her. She looked as if she liked it.

"She looks happy," said Zoé.

"She looks fucking gorgeous," said Diane, who hardly ever swore, and pinched her.

Then she pulled off the gloves, one finger at a time, and laid them on the mantelpiece.

"They're for looking at," she said. "Now I want to feel you."

She turned her around. She walked her backwards to the chaise longue, turned her again, and put a hand between her shoulder blades. "Down." Zoé bent over the curved end of it. She got as far as the corset let her, and there it held her, firmly, around the whole of her middle, with her ass in the air and her cheek on the velvet. She could not curl up. She could not round her back. She could just lie there and be held from all sides. Diane pulled the tights down to her knees, and that was the end of her legs, too.

"Which kind?" said Diane.

"The first. Oh, *please.* The first."

The hand came down on her ass, flat, with a crack. It was a warm, broad pain, and it spread out and ran straight in between her legs. There was another one on the other side. Diane rubbed over it with her palm, and did it again, until everything back there was glowing and Zoé was pushing back toward her hand. Then the fingers slid down, through all that wetness. They were bare and warm, and they went into her pussy as though they had been waiting for it since Tuesday, too.

Diane fucked her slowly. This time, she had not tucked anything away. She had wound the two long loops around her other hand, and held on to them like a rein. With every thrust, there was a small pull, and it went around Zoé's ribs, so that she could feel it everywhere, inside and outside, one single firm grip. She could only take shallow breaths. Each one of them came out as a moan. She heard the wet noises, and the fire, and Diane's own breath, which was going quite fast. "I've got you," Diane was saying, "I've got you, let go, I've got you," and there was nobody left in there who could have held on. She came around those fingers, with her eyes open and her face toward the mirror, and she saw it. She saw it happen to her. It looked good.

Afterwards, she slid to the floor and pushed up the gray skirt, and did not ask, and Diane, still in her blouse and her gold hoops, sank back onto the cream velvet, and wound her hands into Zoé's hair. Zoé had got good at this. She licked her until those long thighs closed around her ears, and until the last great lady of Ferney-Voltaire was swearing like a roofer.

Diane undid the laces one by one. With each crossing, a bit more air came in. There were red lines on Zoé's skin, a whole pattern of them, bones and seams, and Diane knelt in front of her and kissed them, all the way around.

And there, somewhere at the back, a light went on. Somebody yawned. *Stomach,* she mumbled.

*Good morning,* thought Zoé. *You've had a good long sleep.*

It was nothing new. She had had it for as long as she could think, and it would be there tomorrow as well. But she had not known that it could sleep. That made it a completely different animal.

At half past eleven, they raided the kitchen in their dressing gowns. There was still some duck. They ate it with their fingers, straight out of the pan.

# Chapter 10: Kitchen

There was a *Z* on the lunch box. It was a very round, motherly *Z,* and somebody had drawn a small heart beside it.

"That's for tomorrow," said Aoife. "It's only the pie. There's an egg in there as well."

It was Thursday, and it had been raining since Monday. Diane was in Lyon for two days, about a former silk mill. The front office smelled of wet coat. Zoé had come home early, because the last train of thought had left at about three, and she had not had one single idea since. She had a run in her tights. Someone in the parking lot had called her *sweetheart.*

She looked at the heart.

"I'm twenty-four," she said.

"I can see that, love."

"I can make my own lunch! I've got a rule for it now! I don't need, I don't need somebody to put an *egg* in for me. I've already got a mother!"

It was much louder than she had intended. Aoife had been about to close the lid. She stopped. She put the box down on the desk, between the telephone and the invoices, and wiped her hands on her skirt. For once, she was not smiling.

"I know you have," she said. "You don't need a mother. But you do need lunch."

There was nothing to be said to that, and it made Zoé even angrier. "You've been doing it since the first day! *There's nothing of you. Sit down. Eat up.* You look at me as if I was something that the cat brought in. You think I'm a stupid little girl who can't even hold a spoon!"

"I think *you're* stupid?" said Aoife.

She sat down on the edge of the desk. It creaked. She gave a short laugh, but it was not the usual one.

"I'll tell you what I think, then. I've been wanting to since September. You came through that door in July, and you could hardly stand. You'd no color in you, and your hands were shaking, and you explained the internet to me. And Diane was standing back there with a face on her like the first day of the holidays. I know that face. I've known her for five years. I love the bones of that woman. But she wants what she wants, and she always gets it. And I thought, Jesus. That girl would say yes to anything. She'd say yes to the postman."

The rain ran down the window.

"I lay awake over it," said Aoife. "I asked her straight out. *Is this right, what you're doing there?* Twice, I asked her that. The second time was after the business with the notebook, and there were tears. So, no. I don't think you're stupid, love. I think that somebody ought to be keeping an eye on it, and I was the only one in the room."

Zoé had opened her mouth quite some time ago. She closed it.

She had been so sure. She had had Aoife in a drawer since July, with a label on it, front of the drawer, clearly legible. And there had been something completely different in it the whole time.

"I thought you didn't like me," she said.

"I thought *you* didn't like *me.* You alphabetized my spices."

"That was a *present!*"

They looked at each other. There was a twitch around Aoife's mouth.

"It is right," said Zoé. She sat down on the visitors' chair. She started to explain it, noticed that she was about to say *feedback loop,* and stopped. She started again, right at the front. "It's really loud in my head. All the time. When Diane tells me what to do, it's quiet. That's all it is. It isn't because I can't say no. I couldn't do it at the beginning, that's true. You were right about that. But I practiced." She waved a hand at the lunch box. "Look. That was one, just now. That was a really big one."

"It was," admitted Aoife. "I'll be deaf in that ear."

"And what about you?"

"What about me?"

"What's it like for you? You used to go upstairs whenever you wanted to. You were the one who cooked. And now there's always someone sitting there already."

Aoife did not answer. She pushed a paper clip around with one finger. It was the first time that Zoé had ever seen her without anything to say, and it dawned on her that probably nobody had asked. Diane would have wanted to know if she *minded.* That was not quite the same thing.

"It's grand, mostly," Aoife said at last. "I'm not jealous. She was never like that with me, and I never wanted it. She'd get a rope out, and I'd get the giggles." She shrugged her round shoulders. "But it's been nice, being the one who minds everybody. I've four brothers and a sister. I've been doing it since I could reach the stove. And she doesn't need it as much now. And you didn't want it at all." She put the paper clip into its box. "It's daft. You go up those stairs, and you've got a pot in your hands, and you don't know who it's for."

Zoé thought about that. She thought about the first sandwich. She had not even noticed it. She had eaten both halves.

She reached out, pulled the box over to her side of the desk, and closed the lid.

"Is it the one with the mushrooms?" she asked.

"It is."

"I like that one," said Zoé.

* * *

At seven, there was a stew on the stove upstairs, and it needed another forty minutes.

"Then we'll wait," said Aoife.

She had taken off her shoes. She had turned on the old radio on the windowsill, had hunted through two weather reports and a mass, and had found something with an accordion and a lot of drums. She stirred. She had a hand on her hip. First her foot joined in, and then the hip, and then the wooden spoon, and by the second verse, all of Aoife was dancing, in stockinged feet, in front of the stove, singing along in a language that was certainly not French.

Zoé was sitting at the counter and slicing bread. She was careful not to look. You did not stare at somebody who was making such a fool of herself. Then she looked after all.

It was awful, technically. She was behind the beat, and she was not holding her arms, and her feet were just anywhere. She looked wonderful.

"Come on, so," said Aoife, and held out her hand.

"I don't dance anymore."

"That's all right. This isn't dancing. It's waiting for stew."

The hand stayed where it was. It was a warm, square hand with flour on it. Zoé put down the bread knife. It was only to be polite.

She got up. She stepped out onto the tiles, and it happened by itself. Her heels came together. Her toes turned out. Her stomach went in, her ribs closed, and her neck grew long. Her arm floated up and rounded itself as if it were hanging from a thread. *Shoulders. Chin. Hips. Fingers, not like that, softer.* Everything was still there, and it all worked. It had been standing in the wings for ten years, fully made up, and had only been waiting for its cue.

Aoife had stopped dancing. She let her eyes travel down over all of it, from the chin to the toes.

"God, no," she said, horrified. "Who did *that* to you?"

And she took Zoé by the hand and the waist, and pulled her out of it like a cork out of a bottle.

She stepped on Zoé's foot with her very first step. She turned her around, and it was the wrong way, and they both hit the refrigerator. "Sorry," said Aoife to the fridge. There was an awful lot of her. She was soft and hot from the stove. She smelled of thyme. She did not lead, not really, she just set off, and Zoé was in the way or she was not. *Left foot,* it went in the back of Zoé's head. *No. Right. Your back! You're late, you're early, what's she* doing? *There isn't a step like that. Elbow, no, knee, no, that's...*

"You're counting," shouted Aoife over the accordion.

"I'm not!"

"Your lips are moving!"

"I don't know what we're supposed to be *doing!*"

"Nor do I!"

Do it wrong, thought Zoé. That could not be so hard. She resolved to make a mistake. She set her foot down beside the beat, on purpose, and it was an extremely clean mistake, it had perfect tension. She tried again. That one was pretty as well. It was hopeless. She was not able to do it. She had to laugh, and because she was laughing, she did not see the edge of the rug.

She tripped.

It was a real one. Her feet went off in two directions, her arms flew up, and there was nothing graceful about it at all. She let out a squawk, and landed with her nose between Aoife's breasts. Two strong arms caught her around the middle.

"*There* she is," said Aoife.

And it came loose. Zoé felt it go. It was something very old, somewhere behind her breastbone, a hook that had been screwed in so long ago that she had taken it for a bone. She hung there in Aoife's arms, with her toes pointing inward, and laughed, she howled with laughter, and the accordion went on, and Aoife started to turn again with Zoé simply along for the ride. The two of them went stamping across the kitchen, past the fridge and around the table. They were out of time. They were gasping. They were as elegant as two wet dogs.

Back there, someone was leafing frantically through her notes. She could not find the page. After a while, she gave up.

* * *

They each had two bowls. It was still raining.

Aoife had turned off the radio. She was sitting on the floor in front of the oven, because it was the warmest place in the house, with her back against the door and her legs stretched out. She had a glass of red wine on her stomach. She was singing under her breath. It was a slow song. It was in Irish, and it went up a little way and thought better of it, and came down again by another path.

"What's it about?" asked Zoé.

"Someone's gone and someone's sorry. They're all about that."

Zoé listened to it for a whole verse. Then she got up and went down the hall into her room. She lifted the case down from the top of the wardrobe.

The strings were hanging like old laundry. The bow needed rosin. She sat down on a kitchen chair and tuned, and it took a long time, and it sounded like a cat being ironed. Aoife did not say a word. She only shifted a bit, so that there was room on the warm side.

"I don't have any sheet music for it," said Zoé.

"There isn't any."

"What key is it in?"

"I start," said Aoife, "and then that's the key."

She started. Zoé held her violin and did not know where to go. She had learned it for fourteen years. She could play the Bruch concerto from memory. In all that time, nobody had ever told her what to do if nobody told you what to do. She put her finger on a string. It was wrong. She slid upward a bit. It was less wrong. She found a note that did not bother anyone, right at the bottom, and simply stayed on it, and Aoife's voice went for a walk above it.

By the second verse, she dared to try another note. By the third, they were walking next to each other. She scratched, she lost the thread, and once she was so far off that Aoife had to grin in the middle of a line about death. It did not matter. She felt her way through that dark, sure voice as if through a room in which somebody was holding her hand.

It was over quite suddenly. Zoé let the bow sink.

She had been given her first violin when she was four. It occurred to her that this was the first time she had played it.

The wine was finished, and the oven was still warm. They were sitting side by side with their backs against it. The violin lay in its case, on the table. Zoé had her head on Aoife's shoulder. It was an excellent shoulder. It was upholstered.

"I ate your first sandwich," she said, "without noticing. I never said thank you."

"You're welcome, love."

"And the picnic."

"What picnic?" said Aoife, and Zoé felt her smile.

Afterwards, neither of them could say who had begun. Zoé had raised her head to say something about peaches. Aoife had been looking at her already. Her eyes were gray-green, with short copper lashes, and there were freckles even on her eyelids. And then they were kissing, quite slowly, and it was like putting your feet in a warm bath. There was no lightning. There was just more and more of it. Aoife's hand came up and got lost in Zoé's hair, and Zoé's hand lay on a very round, very soft hip, and she did not have the slightest wish to take it away again.

They both stopped at the same moment.

"Oh, now," said Aoife, a bit out of breath.

"Yes," said Zoé. "Wait. We have to, um."

They had talked about it. It had been weeks ago, all three of them at breakfast, and rather theoretical. *You tell each other,* Diane had said, *and if possible before, and not after.* Zoé reached up behind her and felt around for her phone on the counter. She put it on speaker and set it down on the tiles between them.

It rang twice.

"Is something wrong?" said Diane's voice. It was hoarse with sleep. You could hear a hotel in the background, a pipe, an elevator.

"No! Nothing's wrong. We've eaten. I had two bowls." Zoé looked at Aoife, who was pressing a hand over her mouth. "It's only that I kissed Aoife just now. Or she kissed me. It isn't clear. And we'd like to go on with it. So I'm calling before. And not after."

It was silent in Lyon. The pipe gurgled.

"I had been wondering," said Diane then, and she was awake now, and it sounded as if she were stretching out with great pleasure in a hotel bed, "how long the two of you were going to need." She paused. "Aoife?"

"Yes, boss?"

"Are you happy?"

Aoife took her hand away from her mouth. She looked at the phone for a moment. "I am," she said.

"Good. So am I. Zoé, you'll eat breakfast in the morning. And I'd like to hear all about it on Saturday. In detail." There was a click.

They looked at each other. And then the giggling started, and it did not stop all the way down the hall.

It was nothing like it was with Diane. There was, for a start, a lot more talking.

"Wait, wait, my elbow. There. Oh, *hello,* that's lovely, do that again. No, up a bit. *Up* a bit. Jesus, your hands are cold!"

Zoé's bed was narrow, and Aoife filled it. She had got out of her dress like someone opening a window. She had enormous, heavy, freckled tits with pale pink nipples, a round stomach, and an ass that you needed both arms for, and she was not hiding any of it. She lay there in the glow of the big screen like a landscape. Zoé did not know where to begin. She wanted to do all of it at once. She buried her face in all that warmth and heard Aoife laugh, from inside.

"You're like a pup in the snow," said Aoife.

"I love it," said Zoé indistinctly. "There's so *much!*"

"There is. Help yourself."

She did. She kissed and licked and squeezed, and Aoife told her straight out what was good. She liked to have her nipples sucked hard. She liked a hand in her hair. She had copper-red curls between her legs as well, and when Zoé's fingers slid in there, it was hot and soft and as wet as a summer meadow. "Two," said Aoife, "no, make it three, I won't break," and then she took hold of Zoé's wrist and showed her the rhythm, and it was a cheerful one. She did not keep still for a second. When Zoé got her mouth down there and licked her clit, Aoife put both her feet up on Zoé's back, and began to sing out, "Yes, there, there, oh, you clever girl, don't you *dare* stop," and came with a long, loud, happy yell that they must have heard in the park.

"Your turn," she panted.

And Zoé lay down on her back, as one did. She crossed her wrists over her head and held still.

Nothing happened. She opened one eye.

Aoife was kneeling over her with her curls all over the place, and was looking at the hands. She shook her head. She took hold of them, one in each of hers, pulled them down, and planted them firmly on her own ass.

"I've a use for those," she said.

It was a moment before Zoé understood. There was nothing here that she had to keep still for. Nobody was making her wait. She could simply *take part.* She laughed out loud, and dug in all ten fingers, and pulled Aoife down on top of her.

They rolled around. They very nearly fell out of bed. Aoife pushed one of her strong thighs between Zoé's legs, and Zoé rode it, slippery and shameless, and bit her in the shoulder, and Aoife said "Ow, you little savage!" and tickled her until she screamed. Then she had her hand down there. She rubbed her, quick and firm and good-humored, and she was kissing her the whole time, and talking into her mouth, dirty and affectionate and half of it in Irish. There was no edge to climb up to. It just came up, like bubbles. Zoé was still laughing when she came. She had not known that you could do that at the same time.

"More?" said Aoife.

"More," said Zoé.

It went on for a long time. At about two, they ate the pie.

* * *

On Saturday morning, the sun came out.

Diane had taken the first train. She stood in the kitchen doorway in her long gray coat, with her traveling bag in one hand. She had her gloves on. She had not a single hair out of place.

On the table stood the teapot, and next to it lay a violin on yesterday's newspaper. Aoife was leaning against the stove in Diane's dressing gown, which did not close in the front, and was turning over an egg. The second drawer from the top was open. It looked as if it had been hit by a shell. Ladles, whisks, cinnamon, and a screwdriver lay all jumbled up in it, and neither of the two had made any attempt to put it right.

Zoé was sitting cross-legged on her chair. She had a bite mark on her neck, and egg on her chin. Her hair was not behind her ears. Her plate was half empty. She had her mouth full.

"Morning," she said through it.

Diane did not answer. She was just standing there and looking. She looked at the violin for a while, and at the plate for a while longer, and there was something going on in her face that she was not controlling at all. The light fell on her from the side. Zoé, who was collecting them, had not seen that color before. It was not brown, and it was not green. It was both.

Then Diane set down her bag. She pulled off her gloves, one finger at a time, and laid them on the counter, on top of the paprika. She sat down with them.

"Is there an egg for me?" she said.

# Chapter 11: Ropes

The chair had been tied up since Wednesday.

It was one of the ten from the long table. It stood in the corner of Diane's bedroom, with dark red rope around its front legs in a neat ladder of knots, and it bore it with dignity. Before the chair, it had been Aoife's forearm. Aoife had held it out across the desk while she was on the phone with a plumber, and had only said "mind my watch".

"You practiced," said Zoé.

"Of course I practiced. I don't put up a roof without a drawing, either."

It was the first Saturday in December. There was snow on the Jura, right down to the tree line, and the window was a black square with frost in the corners. They had eaten. They had even done the dishes. Now Zoé was sitting on the edge of the bed in her dressing gown, and Diane sat opposite her on the untied sister of the chair, with her sleeves rolled up and a coil of rope in her lap. She was running it through her hands, over and over again, to warm it.

"Give me your hand," she said.

Zoé gave it to her. Diane pressed the tip of each finger, one after the other, and watched the color go and come back.

"This is what I'll be doing the whole time. I'll touch your hands, and I'll ask you. But I can't feel what you feel. If something goes numb, or cold, or if it tingles, then you say so. At once. Not in a minute, and not when it's convenient."

"Numb, cold, tingling," said Zoé. "At once."

"Even if it's lovely just then."

"Even if it's lovely."

"And that's what these are for." On the nightstand, next to the lamp, lay a pair of scissors. They had one blunt, bent tip, like the ones in an ambulance. Diane turned them a little, so that the handle was facing her. "If I need to, I'll cut it. I don't care about the rope. You can buy rope by the meter."

"And Segfault."

"And your hideous word. What do you say when your fingers are tingling?"

"I say, my fingers are tingling."

"When?"

"At once!" Zoé was bouncing on the mattress a little. She had read up on all of it, she had a list of the nerves, and she meant every word. "Can we *start?*"

The corners of Diane's eyes crinkled.

"Take that off," she said, "and kneel."

The rope was softer than she had expected. It came around her chest, above her tits and then below them, and it hissed faintly when Diane pulled it through. Zoé knelt naked in the middle of the big bed with her eyes half closed. She was being drawn. That was how it felt. Diane had the same face that she wore at the drawing board, with the tip of her tongue between her teeth, and she was humming those few bars. She put down a line, looked at it, and corrected it by a finger's width.

"Lie back. Give me this leg."

Diane took hold of her ankle and folded the leg up, heel to thigh, and wound the rope around it. Then she pushed the knee outward, gently, toward the mattress. She stopped after a while.

"Is that too far?"

"No," said Zoé cheerfully. "There's more."

Diane pushed. The knee lay down on the sheet.

"And now?"

"There's still some left. You can put it up here, if you want." She pulled the whole tied-up package toward her ear to demonstrate.

It was quiet for a moment. Diane sat back on her heels. She looked at the leg, and at what was now on view between that leg and the other one, wide open and already gleaming. She passed a hand over her mouth.

"Give me a second," she said.

"Does it look silly?"

"No, Zoé. It does not look silly."

It was funny, really. She had stretched for that for ten years, every morning, with her teeth clenched. It had been for the back row of a theater. Nobody had ever told her that it could make an architect lose the power of speech.

The second leg went the same way as the first. Then it was her wrists. Diane tied them together in front and drew them up above her head, to the bedpost. She made a last knot, tugged at it, and pressed Zoé's fingertips. "Good?"

"Good. Warm. Nothing's tingling."

"Then try to get out."

Zoé tried. She pulled with her arms, and then with her legs, and then with all of it at once, properly, with every one of those small, stubborn muscles. The bed creaked. The rope gave perhaps by the width of a hair, and then it was simply there, on all sides.

Nothing gave. There was nothing she could do.

She let out a breath, from so far down that she had not known there was any air there.

It was so quiet.

It was not just that there was nobody talking in there. This time, there was not even a room for them to talk in. She thought about her hands, and they had been taken care of. She thought about her legs, and somebody had put them away. All her life she had been carrying this body around and seeing to it that it did things right. Somebody had taken it off her hands for the evening. *I'll look after that. You can go and play.*

Diane took her time. She had all the time in the world, and Zoé could not hurry her along. She could not even lift her hips. Diane kissed her way up the inside of one tied leg, slowly, from the knee, and halfway up, where it was softest, she stopped and bit.

Zoé yelled. It was a hot, sharp, glorious pain, and it had nowhere to go, because she could not get away from it. So it went inward.

"Which kind?" said Diane's voice from between her thighs.

"First! It's the first kind. Oh God. Again."

She got it again, on the other side. She got it all the way up, in a row, bite and kiss and bite, and then she got Diane's tongue, flat and hot, right through the middle of her wet pussy, and wailed at the ceiling. Usually she helped. She realized it only now. Usually, some part of her was always pitching in, moving along, making it easy, and checking whether she was doing it well. That did not work here. She was tied up like a parcel, spread wide open, and there was nothing at all to be good at. She had to let it happen.

It happened. Diane licked her, and sucked on her clit, and shoved three fingers up inside her, and her other hand reached up and twisted a nipple, and Zoé could not have said anymore what hurt and what was sweet. It was all one thing, it was red, it was coming up from everywhere at once. "Yes," she said when she was asked, and "yes," loud and clear, and "the first, the first, please," and at some point it was only noise. She came with her whole body pulling at the rope, and the rope held her. It did not let her drop a centimeter. Diane did not stop. She did it to her a second time, right on top of the first, and Zoé cried out so hoarsely that it did not sound like a person, and she was there for all of it. She did not miss a thing.

The knots came off one at a time. Diane rubbed every spot where there had been one. Zoé lay there and let herself be turned over and unpacked, and did not have one bone left. When the last of the rope was gone, she felt so light that she began to shiver. She did not like it. There was so much air around her.

"Come here," said Diane.

She had a blanket, a gray wool one, so heavy that it took both arms to lift. She rolled Zoé up in it, tightly, arms and all, tucked in the end under her feet, and took the entire roll onto her lap. Only a nose stuck out, and some blue hair.

"Better," said the roll.

"Do you want to come out again at some point?"

"No."

"All right."

There was an orange on the nightstand. Diane peeled it and fed it to her, one piece at a time. It was cold and very sweet. Juice ran down Zoé's chin, and she could not wipe it off, and it was wonderful that she couldn't. Outside, it had begun to snow, very fine, across the light of the streetlamp.

"It's completely different, you know," said Zoé after the fifth piece.

"From what?"

"From ballet. That hurt, too. But nobody was *there.* You just did it, and you kept your mouth shut, and it was never enough. This is..." She thought about it. "It goes somewhere. There's somebody at the other end."

Diane put her cheek on the top of Zoé's head. She did not say anything, but her arms got a bit tighter around the blanket.

"I'd always know the difference now," said Zoé sleepily.

She was quite sure of it.

* * *

*Why did the tomato turn red?* Zoé had posted at two in the morning on Thursday. *It saw the salad dressing.*

At four, she had eaten a banana. At four-ten and at four-twenty, she had checked, and there had been two more puns, so she had eaten a cheese sandwich as well. She had done everything right. The storage service had been down all night, for the seventh time that autumn, and she had sat there with Henrik's silence on one line and Pasquier on the other. On Friday, she was in meetings until six. She had not been to bed properly since Wednesday. It was the sixteenth of December.

Now it was half past nine in the evening. There had been fish pie. The bedroom was warm, the lamp was lit, and the rope lay on the bed.

"My arms at the back, this time," said Zoé. "And tighter. I want to be really, properly gone."

Diane looked at her across the coil. "You've had a terrible week."

"That's why."

"Are you too tired for this?"

"No," said Zoé.

It was an excellent *no.* It was short and clear. There was no *but* attached to it, and no *thank you.* She had practiced it for weeks. Diane's face lit up at the sound of it, and Zoé felt the warm glow of having done something well.

It did not occur to either of them to ask whether it was true.

She knelt on the bed with her arms behind her, forearm along forearm, each hand by the opposite elbow. Diane wound the rope around them. Then it went on around her upper arms and her chest, one turn above her tits and one below, and pulled everything back and together. It was much stricter than last time. Her shoulders opened. Her tits stood out in front of her, tight and round, and the nipples were hard before anybody had touched them.

"You're beautiful like that," Diane murmured. She came around to the front, took one of them in her mouth, and bit until Zoé hissed. "Which kind?"

"The first."

"Fingers?"

"Warm."

Diane laid her down on her front, with her cheek on the pillow and her ass in the air. Her knees were pushed apart. She lay on her chest, with her whole weight on it, and the rope creaked. A hand came down on her ass, and then again, in a slow, even rhythm. It burned. The burning spread. Fingers slid into her from behind, wet and easy, in and out, and Zoé closed her eyes and waited for it.

It took longer than usual. Pasquier was still talking. A disk was still ticking. *Shoulders,* it said back there, although her shoulders were tied. *Stomach.* She breathed. She sank. The week let go of her one finger at a time, and at last, at last, it got quiet.

It was lovely down there. It was dark, and warm, and there was no bottom to it.

There was something in her left hand.

She noticed it from a long way off, like a phone ringing in another apartment. It was a tingling. It started at the thumb, and then it was in the next finger. She knew what that was. There was a rule about it. She could have recited it. *Numb, cold, tingling.* It was all written down, and it was perfectly clear, it was just rather far up, and she would have had to climb all the way back up to get it.

And it did not feel like an alarm. It felt like someone she knew.

*Oh, it's you,* thought Zoé.

It had always been there, in the middle of the hardest things. It sat in your toes in the second hour. You did not make a fuss about it. You breathed into it, all the way down into the shoe, and then it was not in your way anymore, it was carrying you. It just meant that you were working. It was part of the process.

She breathed into it.

"Is everything good?" said Diane, somewhere above her.

She did not ask which kind. It was only four words. It was late, and she was out of breath.

"Yes," said Zoé, and she believed it.

After a while, the tingling stopped. Then there was no hand there at all. That was even easier.

A finger touched hers.

She only knew it because there was a change in the rhythm. The other hand had gone still on her back. Something was being pressed, back there. It did not seem to have anything to do with her.

"Zoé. Squeeze my finger."

She squeezed.

"Squeeze my finger, Zoé."

"I *am,*" said Zoé into the pillow.

There was a cold click. Something slid along her arm, flat and blunt, and there was a crunch, and another one, very fast, and the rope fell away from her in pieces. It did not come off knot by knot. It just dropped. Her arms fell down on both sides like things that somebody had left there. She was turned over. She blinked into the lamp. Diane's face was above her, quite calm and extremely alert, and there was no expression in it at all.

"Sit up. Lean on me. Arms down. That's right. I'm going to rub now, it'll hurt in a minute, that's good. Which hand can you feel?"

"The right one."

"Move the right one. Good. And now the left one."

Zoé looked at her left hand. It was lying in Diane's lap. It was white, with a bluish tinge, and hung down from her wrist like a wet glove. She told it to move. She could feel the order going out, and it went as far as somewhere above her elbow, and then there was nobody there who would have taken it on.

"Huh," she said.

"One," said Diane. She was stroking firmly up and down the arm. "Two. Three." She was counting aloud, evenly, the way you count between lightning and thunder. She got to sixty and started again. At some point the pain came, like boiling water. Zoé gasped. Diane nodded and went on counting. The color returned, pink and blotchy. At ninety-four, the ring finger twitched. Then the little one. They closed, very weakly, around Diane's thumb.

"There," said Diane.

She laid the hand carefully on the blanket. She smoothed the sheet next to it. She picked up the scissors, and put them back on the nightstand, parallel to the edge.

And then she began to shake. It started in her hands. It went up her arms and into her shoulders until her teeth were chattering, and she sat there on the edge of the bed, in her beautiful gray blouse, in the middle of all that chopped-up red rope, and could not stop.

* * *

The kitchen light was very bright. It was just before midnight.

Zoé was sitting at the end of the long table with the heavy blanket around her. Her left hand lay in front of her on the wood, on a folded towel, as if they were going to discuss it. She could close it halfway. She could not lift it. When she tried to bend it back at the wrist, it lay there and did nothing. The thumb and the two fingers next to it were buzzing.

It was interesting, in a way. She had never been without a hand.

Diane had put the kettle on, and had then forgotten about it. It had boiled and clicked off some time ago. She stood with her back to the counter and her arms wrapped around herself.

"When did it start?" she said.

"I'm not sure. Ten minutes before? Maybe a bit more."

"Ten *minutes.*" Diane shut her eyes and opened them again. "Did you feel it?"

"Yes. It was tingling."

"We said... Zoé, you *repeated* it to me. Why didn't you say anything?"

There it was again, that question. But it was not like last time. Zoé did not have to hide anything. She wanted to get it exactly right, because that was the rule, and because Diane was so pale. She took her time over it.

"I didn't notice that it was the bad kind," she said. "I did notice it. I even knew the rule. But it felt so familiar. It didn't feel like something going wrong. It felt like work." She searched. "Like when you're doing it properly."

It was the truth. It was the whole of it, clean and complete, without a single excuse in it. She had never in her life been so honest with anyone. She looked up, and waited for it to help.

Diane looked as if Zoé had hit her.

"It's only a hand," said Zoé quickly. "It'll come back. And I've got another one, look." She wiggled it. "I'm fully redundant."

Nobody laughed. The refrigerator started up. Diane was staring at the hand on the towel, but her gaze went right through it, to somewhere else, years away. Her lips moved. It was hardly a sound. It was a name, and it was not Zoé's.

*Solène.*

"Diane?"

"Get dressed," said Diane. "Something with wide sleeves. I'll drive you to the hospital."

* * *

The doctor on night duty was younger than Zoé, or looked it. He had tired eyes and a pen behind his ear. In the next cubicle, somebody was singing a Christmas carol, and had had a great deal to drink.

"And how did this happen?" he asked.

"I tied her up," said Diane. "With rope, arms behind the back. It was with her consent. She was in it for about half an hour, and the left hand was probably numb for ten minutes of that. The pressure was here, on the upper arm." She showed him the place. She stood there in her gray coat, tall and straight, with her braids as neat as if it were nine in the morning, and said it in the same voice in which she would have told him the pitch of a roof. "I should have checked sooner."

The doctor took the pen from behind his ear. He looked at her, and then at Zoé, and there he looked for a bit longer.

"Would you wait outside for a moment, madame?"

"Of course," said Diane at once.

He drew the curtain. He asked Zoé whether that was right, and whether she was safe at home, and he asked it seriously, and looked her in the eye.

"Yes," said Zoé. "It was an accident. I should have said something." She thought about it once more, all the way to the bottom, because that was what one did with a yes. "Yes. I am."

After that he was very thorough. He had her push and pull and spread her fingers. He pricked her with something, and she told him where she could feel it. It was a nerve, he said when Diane was back, one that ran around the bone in the upper arm, quite close to the surface. It had been squashed, that was all. Drunks got it when they fell asleep over the back of a park bench. He tilted his head in the direction of the singing. It would come back by itself. It would take a few weeks, though. He put her in a splint that kept her wrist up, with three wide Velcro straps, and he wanted to see her again after New Year. If it got worse, she was to come at once.

"At once," said Zoé. "Yes."

"Thank you," said Diane to the doctor. She shook his hand.

She did not say anything in the parking lot. She opened the car door for Zoé, and fastened her seat belt for her. It was snowing. She drove with both hands on the wheel, very correctly, at fifty where you were allowed to drive fifty. She was not wearing her gloves. Her knuckles were white.

Zoé watched the flakes come flying into the headlights. She was awfully tired now. It really had been a terrible week.

"I'm sorry," she said, somewhere after the roundabout.

"No," said Diane. "Don't. It wasn't you."

It sounded kind. It also sounded as if it had come from the other end of a very long corridor.

Upstairs in the hall, she stopped in front of Zoé's door. She reached out and pulled the coat straight on Zoé's shoulders. Then she took back her hand and looked at it.

"You ought to sleep in here tonight," she said. "It's quieter. You need your rest."

It was a caring thing to say. Zoé could hear the care in it. She was so tired that she did not hear the other thing.

"Okay," she said. "Good night. I love you."

She had not planned it. It had simply slipped out, between two yawns. She had never said it before.

Diane stood there in the half dark. Her eyes were completely brown, nearly black.

"Good night, Zoé," she said.

# Chapter 12: Dropped

Diane was wearing her gloves.

That was what Zoé saw first. It was Sunday evening, the fourth of Advent, and the kitchen was warm. Aoife had put a little tree on the windowsill, with straw stars on it. And Diane sat at the long table in a charcoal suit and a cream silk blouse with a bow, not one hair out of place, and her black leather gloves lay folded one over the other on the wood, with her hands in them.

"Sit down, please," she said.

She had said *please.* Zoé sat down. She was wearing her pajamas, because of the splint.

All Saturday, Diane had been on a site. On a Saturday, in December. In the evening there had been soup, and Diane had asked about the hand, and had been very friendly. She had knocked on Zoé's door at ten to say good night. She had not come in.

"I've thought about this carefully," said Diane. "I'd like you to let me finish."

"All right."

"I'm not safe for you." She said it perfectly calmly. She had clearly prepared it. You could hear the paragraphs. "I've harmed you twice in two months. The first time it was the notebook. The second time it was the rope. Both times you couldn't tell me, and both times I didn't see it until it had already happened. That isn't your fault. You told me the truth on Friday. You can't always feel it. I knew what you'd been through, and I tied you up anyway, after a week like that, because you asked me nicely, and because I wanted to. I'm the one who's responsible. So I'm the one who has to take the consequences."

There was a straw star that turned slowly on its thread.

"I'm ending it," said Diane. "All of it. The rules, and the clothes, and... us. The room is yours, exactly as we agreed. Nothing about that changes. The contract runs until your apartment is finished. Aoife will be here until the twenty-fourth, and she'll see to it that you have everything you need. I'll be working downstairs a lot. You won't have to see me, if you don't want to."

It was a good text. It had an introduction and a conclusion. It was considerate, and there was not a gap in it anywhere. But something did not match. Zoé looked for it. It was the eyes. The voice was as smooth as a tabletop, and above it there were those eyes, wide open and nearly black. They looked like the eyes of someone who is standing on a ledge.

*She's frightened,* thought Zoé.

But that could not be right. Diane was never frightened. Zoé had not even been able to read her own hand. What did she know?

"I see," she said.

And then she noticed how she was sitting. She had her back straight. She had her heels together. Her hands lay side by side in her lap, the good one and the bad one. The light came from the wrong side, and there was no mirror and no barre, but otherwise it was all there. Somebody was standing in front of her, very elegant and very sure, and was explaining to her that it was over. It was because of her body. It had done something that it was not supposed to do.

She knew what came next. There was really only one line in it, and she knew it by heart.

"Of course," said Zoé. "Thank you."

Something ran across Diane's face, very quickly, like a crack through ice. She knew what that was worth. She of all people knew what it was worth, that quick little yes. She had sworn that she would always ask again.

She looked down at her gloves.

She did not ask.

Zoé got up. She pushed the chair in. She walked down the hall, past the bedroom, past the bathroom. She went into her room and closed the door behind her, very quietly, so as not to disturb anyone.

* * *

*Olive you all,* wrote Zoé on Monday at eleven at night. *Going back to the server room.*

You could type quite well with one hand. You just had to keep it short, and that was good for the jokes. She had put on the olive combat skirt again, and "I identify as a problem". The white blouse was hanging in the wardrobe. Nobody had said that she could not wear it. She simply did not know anymore who that was supposed to be.

*Soup is just a salad that gave up. A thread.*

It got rather long, the thread. She explained in it that gazpacho was a soup with a bug in the heating, that ramen was a distributed system, and that a consommé was what remained when you had taken away everything that somebody might have liked. It was read by eleven thousand people. By Tuesday, it was sixty thousand.

*POLL: Which vegetable has the lowest self-esteem?*

*– Leek (always crying in the shower)*

*– Turnip (nobody turns up)*

*– Celery (is mostly water and knows it)*

*– Peas (just want to be left in)*

The storage service went down on Tuesday, and she brought it back up. On Wednesday it went down again. Everyone else was already half on holiday. She slept in her chair, with her jacket over her knees and the splint on the desk. The servers hummed. It was nice and even in there, the light never changed, and nobody expected her anywhere.

People were writing to her. *You saved my day. I'm crying on the bus. Please never stop.* She read all of it. Somebody had made a drawing of the celery.

*Stomach,* it said. *Good. Chin.* It hardly slept at all now. *Good.* It had never been so pleased with her.

There was a banana on the desk. It had been there since Monday, and it had a *Z* on it. She knew the rule. Four puns, a banana, ten minutes, twenty. She was not stupid. She looked at the banana, and it looked at her. It was only that the rule belonged to somebody. It had been two people's rule. She was not at all sure whether you were still allowed to use it by yourself.

She moved it a bit to the side, so that it would not get in the way of the mouse.

*I'd tell you a joke about pizza,* she wrote, *but it's too cheesy.*

She had already used that one in July. Nobody noticed.

* * *

There was a knock on the doorframe, and then an apple was standing on her keyboard.

It was a red one. It had been polished. Zoé followed the hand up the arm, and the arm up to a dark blazer and a pair of black-rimmed glasses.

"Eat that, please," said Claire Morel. She pulled up the chair from the next desk and sat down on it.

"I'm just in the middle of—"

"I know."

She did not say anything else. She crossed her legs, took a printout from under her arm, and began to read it. It was a budget. She turned a page. She did not look as if she were waiting. But she was not leaving, either.

It was light outside. Zoé could not have said which day it was. She picked up the apple in order to put it down somewhere else. It smelled of apple. It was quite cold and quite real, and all at once her mouth was so full of spit that she had to swallow.

She bit into it. The crunch was tremendous.

Claire turned a page.

She got all the way around it once before Claire spoke. "I read the one about the soup," she said. "It's very good. My sister sent it to me, from Bordeaux. She has no idea that you work for me." She took off her glasses and cleaned them on the hem of her blazer. Without them, she looked younger, and quite tired. "And I thought, last July there was a week like that, too. And at the end of October. I'm afraid I always noticed it only afterwards. I'm not very good at this sort of thing. I should have come with an apple in July."

Zoé had stopped chewing.

"You don't have to tell me anything," said Claire. "But I've been running operations for eleven years, and I've learned one thing in that time. The people who fix it for everyone else are always the last to open a ticket."

It got a bit blurry around the edges, the desk, and the banana. Zoé looked very hard at the core of the apple.

"What day is it?" she asked.

"Thursday. The twenty-second. It's ten in the morning." Claire put her glasses back on. "The lab closes tonight, until the new year. Henrik is on call, and he's looking forward to it. You're going home now, with pay. That isn't a suggestion."

"But the third node—"

"Zoé," said Claire. It was one word, and it was friendly, and then she simply waited. It occurred to Zoé that she had never noticed how good Claire was at that. She had probably been doing it for years.

She put on her jacket. It took a while, with the splint. When she had got as far as the door, she turned back, took the banana from the desk, and put it in her pocket.

She ate it on the bus, because you could not drive with a splint. Nobody had told her to.

* * *

She slept until it was dark.

When she came into the kitchen, there was a light on over the stove, and in the light stood a pot. Next to it there was a bowl, and next to the bowl there was a spoon. The potatoes were so soft that you could mash them with one hand. There was a note. *Two at least. A.*

Zoé took the bowl to the big table and sat down. The house was very quiet. The little tree stood on the windowsill. She had the first spoonful, and it went down hot all the way to her toes.

Then she heard it, through the floor.

"—read it as well as I do!"

She had never heard Aoife shout before. She had heard her shout at plumbers, but that was more like singing. This was different. There was no smile in it.

"You've been sitting down here for four days with that bloody phone in your hand. I've seen you! You read every one of them. You go white, and then you turn it over and draw another window. What are you waiting for? D'you want her to put it on a *poster?*"

A murmur. That was Diane. You could not make out the words.

"No. No! Don't give me that. *Safe.* She's sleeping in a *chair,* Diane! You're not protecting her. You're protecting yourself. You got a fright, and you ran, and you've put a nice suit on it."

A murmur, shorter.

"Then sack me," said Aoife.

It was dead silent down there.

Zoé had stopped with the spoon in midair. This was Aoife's job. It was also most of her life. Her family was in Cork. Here she had a small apartment, and this house, and this woman, whose bones she loved. She had put all of it on the table, just like that. She had done it for Zoé.

"I'm going home on Saturday," said Aoife downstairs. Her voice was rough. "I'm going to sit there between my mammy and a goose, and I'm not going to be able to swallow a bite. You go up those stairs, or you don't. But don't tell me that it's for her."

A door slammed. A little later, the front door slammed as well. After that there was nothing for a long time.

Zoé looked into her bowl. She put the spoon in and went on eating. It was very good stew. She ate it slowly, right down to the bottom, and got herself a second one. With every spoonful, something in her got warmer and clearer, like a window that somebody was wiping from the inside. She could think again. She had not been able to think since Sunday. She had believed that it was grief. A good part of it had been low blood sugar.

*You're protecting yourself.*

So she had seen it. On Sunday, above the bow. She had seen it, and it had been *right there,* and she had thought, *what do I know?*

She laid it out in front of her, next to the splint, and looked at it from all sides, thoroughly, as she would have done with any other incident. What exactly had happened? She had made a mistake. All right. She had not recognized a signal. She had reported it afterwards, completely and truthfully. She had said *I'm sorry,* and she had said *I love you.* And two days later, someone had sat down across from her and had read out a decision. It had been about her body, her head, her safety, and her bed. It had been made without her. Nobody had asked her a single question. *I'd like you to let me finish.* And she had *thanked* her for it!

There was a strange feeling in her stomach. It was hot, and it was getting bigger, and for once it was not hunger. She did not recognize it at first. She knew it well enough from work. She got it when Pasquier explained her own ideas to her, or when somebody rebooted something without looking at the logs. She just had never had it on her own account.

*How dare she,* thought Zoé.

It was a magnificent thought. She had another potato with it.

* * *

It snowed all through Friday. By evening, it lay on the windowsill as high as a hand.

Zoé was sitting at her desk with the lamp on. She had slept, she had showered, and she had eaten three times, by the clock. The green notebook was open in front of her. She had never yet drawn a circuit diagram in it. She had been writing in it since noon, with a lot of crossings out.

It was a little after ten when she heard steps in the hall.

They stopped outside the door. It was a long time before anything happened. Under the door, there were two shadows in the strip of light, close together.

Then somebody knocked.

Zoé put the cap on her pen. Her heart was thumping. She got up and opened the door, about as wide as her own shoulders, and stayed standing in the gap.

She would hardly have recognized her. Diane had her hair down. It had not been combed. She was wearing an old gray sweater that was too big for her, and there were shadows under her eyes, and her hands were bare. She was holding a plate with both of them. On the plate lay a croissant.

"I've read everything," said Diane. She had no voice at all. "Every one of them. Since Monday. I was... I'd like to... You have to eat something. May I come in?"

She had come up the stairs. She was here. Zoé had imagined it for five days, in the chair, on the bus, and in her bed. She had only to take one step to the side. She would be held then, and fed, and it would be quiet.

"No," said Zoé.

Diane flinched.

"Not yet," said Zoé. "And I've eaten already, thank you. There was stew. I had the last of it at seven."

It had not even been loud. It was not a tripe sort of *no.* It just stood there between them, on the threshold, on its own two feet. Diane looked down at it, or perhaps she was looking at the threshold. It was the same one she had tapped with her knuckle in September. *That goes for me as well.* She had both feet in front of it. She had not moved forward by so much as a toe.

"You've eaten," she said. The plate had started to tremble slightly. "By yourself."

"There was an apple first. That was Claire. And the banana was me."

"Good," whispered Diane. "That's good. That's..." She breathed in. "Then you don't need me for that. May I tell you something all the same? I can do it from here."

Zoé leaned against the doorframe. She put the hand with the splint into the crook of her other arm, because it was heavy.

"Yes," she said.

It took Diane two attempts to start.

"Solène never said stop," she said. "We were together for a year and a half. I thought that I was good at it. I thought that *we* were good at it. She could take so much, and I was proud of her for that. I told her so, all the time. And she'd smile. And then it ended, quite amicably, she got a job in Nantes. And seven months later, I got a letter."

She was looking at the croissant as she spoke.

"It was four pages long. It wasn't angry. It was a list. She'd written down everything that had been too much. With dates. The time with her knee. The time in March, when she couldn't lift her arm for a week, and told me she'd slept on it badly. All those times. And at the end it said, *I thought that you'd notice.*" Her mouth twisted. "I hadn't noticed one of them. Not one, Zoé. I'd have sworn in court that she was happy."

The heating clicked. Zoé did not say anything. She had learned that from her.

"And on Friday I said, squeeze my finger. And nothing happened. And I wasn't there anymore. I was in March. When you told me that it had felt like *work...*" She shook her head. "I had all those fine reasons on Sunday. I'd written them down, I'd learned them by heart. But I wasn't thinking about you at all. I was scared. I was so scared that I couldn't feel my feet. I just wanted to be somewhere where I couldn't do it to anybody. And I told you that it was for your own good. I'm so ashamed of that."

So it had been true. It had been right there above the bow, in plain sight, and Zoé had read it correctly.

It was a peculiar thing to be happy about at a moment like this. But it was the most important measurement of the entire week.

"I saw it," she said. "On Sunday. In your eyes. And then I thought that I must be wrong."

"You weren't wrong."

"No," said Zoé. "I wasn't."

They looked at each other. The snow was ticking against the window. In the light from the hall, Diane's eyes were red around the edges, and in the middle they were brown, simply brown, like anybody's.

"But that doesn't make it any better," said Diane quietly. "That's the thing. I've been turning it over all week. I was a coward, but perhaps I was right all the same. You can't always tell. And I can't always see it. And you told me yourself, this autumn, that somebody threw you out once, and that it was the best thing that ever happened to you. It saved your life. You'd never have gone by yourself." She swallowed. "Maybe this is the same thing. Maybe I'm the thing that you'd never leave by yourself."

There it was. Zoé had known that it would come. She had found it on Monday night, in the server room, and it had scared her to death, because it was such a good argument. She had carried it around with her for five days. She had shaken it, and tapped all over it, and tried to get in from every side. It was only yesterday, somewhere around the second bowl, that she had found the place where it was hollow.

"No," she said.

"But you said—"

"I know what I said. It's not the same. Ballet was *killing* me, Diane." She was amazed at how steady she sounded. "You feed me."

Diane opened her mouth. Nothing came out.

"I could see that it hurt you when I went without lunch. *She* liked it. She said it suited me. You cut the rope. You said *sorry.* It's not the same thing just because it hurts in both of them. I can't always tell in my hand. All right. That's a bug. But I can tell about *this.* I've been looking at it for five days." She had let go of the doorframe. She was standing on both feet, and they were pointing forward. "And there's something else. She threw me out because I had changed. That was awful, but at least it was about me. You're throwing me out because *you* got scared. And you decided it all by yourself, and put on a suit, and told me it was over, and you didn't even *ask* me. I was sitting right there! I'd have had some things to say!" Her voice cracked. She did not care. "I don't accept that. I'm not going to be dropped again because somebody else thinks it's better for me. No. *No!*"

It rang all the way down the hall.

Something slid. It was the croissant. It skidded across the tilting plate and stopped just at the rim. Tears were running down Diane's face. She was not doing anything about them. She was looking at Zoé, in her pajama bottoms and her problem T-shirt, with her hair standing on end, and a splint, and her chin up, as if she had never seen anything like it in all her life.

"No," she repeated. She nodded, several times. "No. All right."

"All right *what?*"

"With words," said Diane, and wiped her face on her sleeve. "Yes. I was wrong. I'm not dropping you. I don't want to. I never wanted to. I love you. I should have told you that in the hall. I wanted to say it so much that I couldn't say anything."

Zoé had to look at the ceiling for a moment. There was a beam up there as well.

"Good," she said, when she could. "Then I've got a list."

"Of course you have," said Diane weakly.

She fetched the notebook from the desk. She stood in the doorway again and cleared her throat.

"One," she read. "Diane never again decides alone that it's over. If it's over, then we both decide that, and both of us are sitting down. Two. Zoé is bad at noticing. That's a known bug. It isn't a crime, and it isn't a reason to throw away the hardware. There's a workaround. Diane doesn't ask if everything's good. She asks *which kind,* and she checks. By hand. And by the clock, every five minutes, whether anybody feels like it or not. Three." She turned the page. "If one of us is scared, she says so on the same day. Not in a suit."

"Not in a suit," said Diane.

"Four. No ropes until the hand is healed. And then only when both of us want to, and not after a night shift. Even if I ask nicely. *Especially* if I ask nicely. Five." It was the one with the most crossings out. She did not need to read it. "I kneel because I want to. Not because I can't stand up. And if I want to get up, I'll get up. And then I'll still be here."

It was quiet for a bit.

"That's all," said Zoé. "For now. It's version one."

Diane had listened to it right to the end, without interrupting, with the plate clutched to her chest. She stood up a little straighter. There was a bit of color in her face again. "Yes," she said. "To every one of them. Yes." Then she hesitated. "May I add something?"

"You can propose it."

"I'd like you to say no to me more often."

Zoé considered her. She considered the hair, and the horrible sweater, and the croissant, which was hanging on to the rim with its last strength.

"No," she said.

It took a second. Then she felt it start in the corners of her mouth. She tried to stay stern, and it was no use, her whole face was going. Diane made a sound like a hiccup. She had a hand over her eyes, and her shoulders were shaking, and you could not have said which of the two it was, laughing or crying.

Zoé took hold of the door and opened it, all the way, until it bumped against the wall.

"*Now* you can come in," she said.

But they did not get very far. They ended up on the floor, right there on the threshold, with their backs against the two sides of the frame and their feet all tangled up in the middle. The croissant was from that morning, and a bit tough. Diane broke it in half. She held out the bigger half, and then stopped and looked at it, and looked at Zoé.

"Which kind?" she said.

"The first kind," said Zoé, with her mouth already full. "Definitely the first."

Somebody sniffed. Aoife was standing at the end of the hall in her coat, and Diane got up off the floor, went to her, and said, "You were right, and you're not sacked." "I know I'm not," said Aoife, "who'd do your invoices?" and hugged her until something cracked.

Later on, they lay in Zoé's narrow bed, in Zoé's room, under the heavy blanket. They had left the door open. Diane had her nose in Zoé's hair, and one arm around her, and her fingers were closed very lightly around the ones that stuck out of the splint. Every now and then she pressed them, one after the other. She was doing it in her sleep.

It was still snowing. The line on the big screen was perfectly flat.

*Shoulders,* mumbled somebody at the back.

*Tomorrow,* thought Zoé.

# Chapter 13: Private

Aoife was going to miss her bus, and she did not care.

"Sit," she said. "The pair of you. I've a plane at one, and I'm not getting on it until I've seen you eat."

She was standing at the stove in her winter coat, with her suitcase next to her like a dog. It was Saturday morning, the twenty-fourth. The snow had stopped in the night, and the light in the kitchen was so white that everybody looked a bit ill. Diane was wearing the horrible sweater from last night. Zoé had egg on her splint.

They had slept in a bed that was eighty centimeters wide. Neither of them could turn her head to the left.

"There's a guinea fowl in the fridge," said Aoife. "I ordered it at the start of the month. It's for the two of you, if there was a two of you. I've left notes." She put a plate in front of Zoé, and picked up the knife, and reached over to cut her bread for her. She stopped, with the knife in the air. "D'you want me to do that, love? Or will I leave it?"

Zoé looked at her left hand. She looked at the bread. It was a very crusty one.

"Yes, please," she said. "Do it."

Aoife cut it into eight small pieces. She looked extremely happy.

Down in the yard, somebody leaned on a horn. It was Marc. The bus had left some time ago, and he had been told to come at a quarter past, just in case. Aoife hugged Diane, and it took a while, and one of them said something that Zoé did not hear. Then it was her turn. She disappeared up to the ears in wool and thyme.

"Mind her," said Aoife into her hair. "She's the one who'll need it." She picked up her suitcase. At the top of the stairs, she turned around once more. "Have you told your mammy yet?"

"Told her what?" said Zoé.

"Told her what, she says." Aoife shook her head and went down the seventeen steps. You could hear her all the way out to the van. "*Marc,* my darling! Is that ice on the road, or are you only pleased to see me?"

Then it was quiet. Diane was very busy with a crumb.

"You don't have to," she said.

"I know," said Zoé.

She thought about it properly, as far as the last piece of bread. Then she went to get her phone.

She did it sitting on her own bed, with the splint in her lap. Diane had asked if she ought to go out, and had been told that she ought to stay. So she sat next to Zoé, very upright, and had laid a hand on her back.

It rang twice. There was a click, and then a second one, because her father always picked up the other telephone.

"Zoé," said her mother. "We are having tea."

"Hello, Maman. Hello, Papa. I only wanted to, um. It's about where I'm living. You remember that I said it was with someone I know from work? Well, that's not incorrect, technically, because she did the roof, but in a wider sense it was a bit misleading, and in September I ought to have—"

She heard herself. She was giving them reasons. She had not even got to the thing yet, and she was already on the third reason.

*Say your sentence,* thought Zoé. *Then stop.*

She took a breath.

"Papa asked me if that was a new jacket," she said. "It belongs to a woman. I'm with her. I'm very happy."

And she stopped.

It was silent at the villa. She could hear the clock over there. One. It was a terrible method. How did Diane stand it? Two. There was so much that you could have said now. She had a chart. Three. The hand on her back had stopped breathing, if a hand could do that.

Four.

"What does the lady do for a living?" asked her mother.

"She's an architect."

"So it *was* the jacket," said her father, deeply satisfied. "I said so at the time."

"You did," said her mother. There was a small sound, porcelain on wood. "You have been looking better since the summer. I had wondered what it was." She thought for a moment. "Is it serious?"

"Yes," said Zoé. She did not even have to look.

"Is she good at it?" asked her father. "At architecture?"

"She's *very* good. She changed to twenty-two centimeters."

"Ah," said her father, with respect.

"And I've hurt my hand," said Zoé, "but it's healing. You'll see it when you see me."

That was all. She looked at the open door, and at the empty hall, and thought of a green van on its way to the airport. That was a second chapter, and it had red hair. *One thing at a time,* she thought, and kept her mouth shut.

"Very well," said her mother. "Then we would like to get to know her. Does she eat fish? Is tomorrow convenient?"

Zoé held the phone against her chest.

"Do you eat fish?" she whispered. "Is tomorrow convenient?"

All the color had gone out of Diane's face.

"*Tomorrow?*" she said.

* * *

"I'm not made of paper," said Zoé.

"I know."

"You're touching me as if I was wet paint."

It was Christmas Eve, and it was late. They had cleaned the whole house, although it had been clean before, and had eaten soup. Outside, the bells had been ringing for midnight mass and had stopped again. The lamp was on in Diane's bedroom. There was no rope anywhere, and the tenth chair was back at the long table, as if it had never been anything but a chair.

Zoé sat on the edge of the bed in her pajamas. Diane knelt in front of her in a white nightshirt, with her hair down, and had just opened the top button. It had taken her about a minute. Then she had taken her hands away and laid them in her lap, one on top of the other, like something that might go off.

She had held Zoé all night. She had kissed her on the forehead, and on the hair, and on each finger that stuck out of the splint. It had been lovely. It had also been the way you kiss somebody who is ill.

"I want to," said Diane. "I want to so much that I don't know where to look. It's them." She looked down. "I don't trust them. Last time I thought that everything was wonderful, and they were just going on."

Zoé looked at the hands as well. They were good hands. They were long, a little rough at the fingertips, and at the moment they were useless. They were like a machine that somebody had switched off in a fright, and now nobody dared to press the button.

Well, she knew about that.

"Right," she said. "Nobody touches anything until I say so."

Diane raised her head.

"I'm sorry?"

"Nobody touches anything. We're going to start it up again, slowly, one part at a time. I'll tell you what to do, and you'll do exactly that, and not one thing more. And if there's a funny noise, we stop and look." She pointed. "Right hand. Here."

There was a twitch at the corner of Diane's mouth.

"Do I need to buy two disks?" she asked.

"Not the cheapest," said Zoé.

So Diane undid the buttons, one after the other, because she had been told to. She pushed the pajama top off Zoé's shoulders and drew the left sleeve very slowly over the splint. The splint was given a pillow of its own. It lay there like a guest who has come too early.

"Now here," said Zoé. "Both of them. Properly."

Two hands closed around her tits, warm and a bit shaky, and she sighed, right down to her toes.

"Like that?"

"Harder. I'll say if it's too much. I'm awake, I've slept, and I've had two bowls of soup. You can believe me."

Diane believed her. You could feel it happen, it came back into her fingers bit by bit. Her thumbs began to move. Zoé told her where to kiss, and Diane kissed her there, on the throat, and between her breasts, and on the nipples, and sucked on them until Zoé forgot what she had been going to say next. It was funny to be the one who decided. It was not what she would have picked for every day. But she knew how to bring something up that had crashed, and this was somebody she loved.

"Take that off," she said, and tugged at the nightshirt.

She had only one hand, so she used it well. She pushed Diane down on her back and lay on top of her, on her right side, with a thigh between her legs, and stroked her way down over the soft stomach. Diane was so wet that she drew in her breath when Zoé's fingers touched her. She grabbed the sheet with both hands and held on to it.

"You can touch me," said Zoé. "I said so. I'm saying so now."

And Diane let go of the sheet and put her arms around her.

Zoé knew the way by now. Here, and not so fast. She circled over her clit and slid two fingers into her, and drew them out again, and took her time. She watched the face below her, with all that dark gold hair spread out around it. The first night, Diane had pressed her lips together and had shut her eyes, and only her hips had given her away. Now she looked at Zoé. Her eyes were green, and they were swimming. She did not press anything together at all. When she came, it was loud, it was a long, broken sound that seemed to have been on its way since Friday a week ago, and then she cried, and laughed at herself for crying, and Zoé kept her fingers where they were until it was over.

"Did you hear a funny noise?" said Diane, when she could.

"I liked the noise," said Zoé.

She rolled onto her back, and put the splint back on its pillow. Her heart was thumping. It was quite a small thing that she wanted now. She had been thinking about it for a while, and had looked at it from all sides, and it was all right.

She held out her right arm and laid it on the sheet above her head.

"This one," she said. "Only this one. Hold it."

Diane did not move.

"Which kind?" she asked. It was barely a whisper.

"The first. I looked twice."

The hand came slowly. It closed around her wrist, and it was very light, and then it was not light anymore. It held. And there it was again, that deep, warm drop inside her, as if somebody had opened a door at the bottom of a staircase. Zoé made the sound that she had made in August.

"Oh," said Diane. "There you are."

She did not need any more instructions after that. She lay half on top of her, heavy and warm, and her other hand slid down between Zoé's thighs, where everything was slippery and swollen. She stroked her until she was squirming, and then she pushed two fingers into her, and Zoé pulled against the hand on her wrist, only to feel that it was there. Every now and then, a thumb pressed the tips of her fingers.

"Warm?"

"Warm. Don't *stop!*"

"I'm not stopping. I'm checking."

"Then check *faster!*"

Diane laughed out loud, with her mouth against Zoé's breast, and it ran right through her, and so did the fingers, deep and steady and quite sure of themselves again. It did not take long. Zoé came with her back arched and one arm held fast, and it was not the biggest one that she had ever had. But halfway through, she opened her eyes, and there was Diane, who was watching her, and who was not afraid.

They lay there. A lump of snow slid off the roof and landed in the yard with a thud.

"System's up," said Zoé.

"Any errors?"

"One warning." She yawned. "It's got to be polite to physicists tomorrow."

Diane groaned, and pulled the blanket over both their heads.

* * *

"Not in a suit," said Zoé.

Diane was standing in front of her wardrobe in her underwear, with the charcoal jacket in one hand and the trousers in the other. It was half past eleven on Christmas Day. She looked down at the hanger as if somebody else had put it there.

"It's only that they're both *professors,*" she said.

"They're not professors. They're just like that."

Diane hung the jacket back up. She smoothed the lapels. She took a breath.

"I'm scared," she said. "It's the same day. I'm reporting it."

"Good," said Zoé, and kissed her on the shoulder. "Take the green one."

There were four plates on the long table. The guinea fowl was in the oven, with Aoife's three notes stuck to the door.

At noon exactly, the bell rang.

They stood in the hallway, side by side, with snow on their shoes. Her mother was wearing her good gray coat and carrying a bag made of folded cloth. Her father had put on a tie. He put his palm against the wall.

"Clay," he said happily.

"They open up at night," said Diane. "All the way up through the stairwell." And then she remembered that she had not said hello yet, and turned red. Zoé thought it was wonderful.

The guinea fowl came with chestnuts and red cabbage, and it was not ruined at all. The questions went on the table between the bread and the salt, just as Zoé had always known they would, and were looked at from all sides.

What did Madame Dufer build? How did one calculate a thing like that? Her father wanted to know what the heat pump managed at minus five. Diane told him. He worked it out on his napkin and got two point eight.

"Two point seven," said her mother.

"I measured two point nine," said Diane.

They both looked at her with new respect.

"We still have gas," said her father. He said it the way other people admit that they smoke. "The boiler was very modern when we renovated."

"When we renovated," said her mother.

"And solar?" Diane had sat up straight. "On the roof?"

"Trees," said both of them.

Diane opened her mouth. You could see her taking the whole villa apart in her head and putting it back together with thicker walls. Zoé nudged her foot under the table. That was for another day.

"It's a lovely curve, the one at minus five," said Zoé. "I could show you. I mean, technically, I have a physics degree."

Her father put down his fork.

"Technically," he said, "you have half of one. You could have had the other half. You told us it was the pandemic."

"It *was* the pandemic."

"It was the sofa," said her mother.

"'Technically,'" her father explained to Diane, "is what people say when the error bars are bigger than the result." He was enjoying himself very much.

Zoé was laughing. She had her elbow on the table. *Elbow,* it said, and she saw her mother see it. She left it where it was.

"And your hand?" said her mother.

It got a bit quieter. The splint was lying next to the plate, with its three wide straps. You could not overlook it. Zoé had only said on the phone that it was healing.

"That was my fault," said Diane. She had put down her knife. She was very pale, and she looked Zoé's mother in the eye. "I ought to have—"

"It was an accident," said Zoé. "We were both there. A nerve got squashed. I've been to the hospital, and it's healing. The rest is private, Maman."

There it lay, between the cabbage and the bread. She could have said *it's fine.* They would have passed the potatoes, and nobody would have believed it. This was not a word that they used at home. She was not sure that anyone had ever tried it.

Her mother turned it over and looked at the other side.

"Private," she repeated. She nodded slowly. "I see. Yes."

"A nerve grows a millimeter a day," said her father, in the direction of the cabbage.

"Only if it's cut. Is it cut?"

"Squashed," said Zoé.

"Then it doesn't have to grow. Then it's weeks."

"Six," said Zoé. "I can already do this." She raised one finger, a little, and they all admired it.

Her father folded up his napkin with the heat pump on it. He was not a man who asked questions about people. You could see him looking for the formula.

"Are you good to her?" he asked Diane.

The swifts were gone, and the windows were shut, and there was nothing to hear but the snow sliding off the roof.

"I try to be," said Diane. "I've got it wrong. Twice. I told her so, and she told *me* so, rather louder. I'm trying to get better at it."

He considered that.

"That's a method," he said.

Zoé reached for the bowl and took another helping of chestnuts, because they were good. It was only when she had her mouth full that she noticed her mother's hand. It had come up off the tablecloth, to pass her the bowl, as it always did. It hung there in the air for a second, with nothing to do. Then her mother laid it back down, very carefully. She did not say anything. She watched Zoé eat.

After the pear tart, her mother folded her napkin.

"May I see your room?" she said.

The door was open. She stopped in front of it all the same, with the tips of her shoes exactly at the threshold, until Zoé said, "Come in, Maman."

She did not touch anything. She looked at the desk, and at the bed, which was not made very well. She looked at the big screen with the flat line. She looked at the door for longer than at anything else. The key was in the lock, on the inside.

"This belongs to you?" she said.

"Yes. Whatever happens. It's in the contract."

Her mother nodded. It was the same nod that she gave to a calculation when she had gone through it and found nothing.

In the kitchen, the violin was lying on the sideboard. It was out of its case, and somebody had put a tangerine next to it. Her mother saw it at once. She stepped closer and touched the A string with one finger. It was a little flat.

"You've been practicing," she said.

"No," said Zoé. "Playing."

"What are you playing?"

"I don't know. There isn't any sheet music."

"Then how do you know what comes next?"

"You don't," said Zoé. "That's the whole point. It sounds terrible to start with."

Her mother thought about this for some time. She had her back very straight. Behind them, Diane had begun on the dishes, and was trying hard to look like someone who was not listening.

"When your hand is well again," said her mother, "I would like to hear that."

Then she remembered her cloth bag. She untied the knot and took out a jar with a red lid.

"It's furikake," she said to Diane. "So that there is some here."

She did not hand it over. She went to the spice shelf herself, looked at the order for a moment, or at what Aoife had left of it, and put the jar between the cinnamon and the paprika. She turned the label to the front.

"Thank you," said Diane. She had to say it twice, because the first time nothing came out.

From the long room came the voice of Zoé's father, who had found the batteries on a drawing and was asking somebody how big they were. "Thirty kilowatt hours!" Zoé called back, and wanted to go and show him. In the doorway, she turned around once more.

Her mother had taken the dish towel from its hook. Diane washed, and her mother dried, and they were not talking. The snow light came in through the window. There was a plate, and then another plate. And her mother had shifted her weight a little, onto one foot, and had put her hip against the counter.

She was leaning on it.

Zoé did not say a word. She went to explain the batteries.

* * *

"She *leaned,*" said Zoé.

"I know," said Diane into the sofa cushion. She was lying on her face, in the green dress, with one arm hanging down to the floor. She had been lying like that since the car had turned the corner. "I was standing right next to her. I didn't breathe for six plates."

Zoé was sitting on the rug with the phone in front of her. It was on speaker. It sounded as if there were about thirty people in it, and a dog.

"Who leaned?" shouted Aoife from Cork. "Leaned on *what?* Shut up, Declan, I'm talking to my women! Did they like the bird?"

"They had seconds. My father took one of your notes home. He says that it's very well structured."

"I *like* that man. And did you tell them about me?"

"No," said Zoé. "One thing at a time. You're the second chapter."

There was a short silence, or what passed for one in that house.

"That'll be the good one, so," said Aoife, very pleased, and then somebody dropped the goose, and she had to go.

It got dark. Diane turned over onto her back. Bit by bit, she became a person again.

"What does one eat it with?" she asked the ceiling. "The furikake?"

"With rice."

"Do we have any rice?"

It was ten at night, and nobody was hungry, strictly speaking. They cooked it all the same. Zoé washed it with one hand, three times, until the water ran clear. Then they sat down across the corner from each other, at the end of the long table, each with a small bowl, and Zoé unscrewed the red lid and shook it over the top. There was sesame and seaweed, and those little crunchy yellow bits.

Diane took a careful spoonful. She thought about it.

"Oh," she said.

"Yes," said Zoé.

It tasted of being eight years old. It always would. She put another spoonful into her mouth, and looked under the table, just to make sure.

Her feet were on the floor.

# Chapter 14: Chosen

"To Didier you have to be rude," said Aoife. "He's heartbroken if you're not. And the other fella wants it in writing, with bullet points, or he lies awake."

She had just put down the phone twice. First she had asked someone whether he had been dropped on his head as a baby, and he had roared with laughter and promised her the windows for Thursday. After that she had dictated a list to someone else, very softly, with seven items, and had spelled out the last one. It was the middle of January. Zoé was sitting on the edge of the desk, eating a pear.

She stopped chewing.

"Say that again," she said.

"What, about the head?"

"No. The other one."

Everyone needed something different. It was so obvious. Diane waited, and it worked with everyone who could hear a silence. Aoife teased, and it worked with everyone who liked to laugh. And for half a year, Zoé had been *talking* to a man who did not listen. He was not being rude. There was just no service running on that port.

But he answered every ticket within the hour. He answered them at length. He was positively chatty in there.

"He *reads,*" said Zoé. "Aoife! He's a cat, and he reads!"

"Good for him," said Aoife.

It came to two pages. She needed three evenings for it. Her left hand was still slow, and at night she still wore the splint, but on the keyboard she had all ten fingers again. She did not write *Dear Henrik.* She did not write that she had been trying to tell him this since the twelfth of July. She left out the jokes, all of them, and it hurt a little. There was one graph, one assumption, and one calculation, and at the end there was a line about how you could prove her wrong.

She sent it off at four in the afternoon and ate an apple.

The answer came at eight minutes past three in the morning. She found it at breakfast. It was five pages long. He had found a mistake in the second paragraph, had corrected it, and had then recalculated everything twice. There were footnotes.

It began with the words: *Why has nobody told me this?*

* * *

The node died on a Tuesday.

Henrik had tried out the new version on a hundred machines for three days and had then put it everywhere, which was indecently fast for CERN, but it was urgent, and nobody wanted to live through another outage.

It was number three, of course. It went at eleven minutes to ten, in the middle of the morning rush, just like that. Zoé had the curve on the wall, on the big display in the corridor. She was standing in front of it with a cup of tea, by chance.

There was a small dip.

She held her breath. Thousands of clients had just noticed that nobody was answering them. Thousands of them were about to try again. *Wait,* she thought. *Wait. And every one of you a different time.*

The line shivered. It made a little dent, no deeper than a thumbprint in dough. Then it rose again, and went on straight ahead, as if nothing had happened.

Nothing *had* happened. No phone was ringing. Nobody came running down the corridor. Somewhere out there, two hundred physicists went on working and would never know. It was the most beautiful thing that she had ever made, and it consisted of the fact that you could not see it.

"Oh, well *done,*" she said to it, and her voice wobbled a bit.

In the meeting on Thursday, it was the same room and the same table. It was snowing. Zoé was wearing the charcoal blazer and the plaid skirt with the gold threads. Under the blazer there was a new T-shirt. *[citation needed]*, it said, over a faint Wikipedia logo.

"Now, on the storage thing," said Pasquier. He leaned back. The chair creaked. His voice had become low and slow. "I think we can say that the approach has paid off. What we did there, you see, is that on the client side, we introduced a kind of—"

"That is Zoé's," said Henrik Lund.

It got very quiet. It was not that he had spoken loudly. It was that most of them had never heard him speak at all. He had raised his head from his screen, and was looking around, a bit dazzled, like someone who has come up out of a cellar.

"She wrote it down," he said. "It is very clear. I can send it to you." He thought about it. "There was one mistake in it," he added, to be fair. Then he went back to his screen.

Zoé looked at her hands. They were lying on the table, on top of a pair of black gloves. She could feel a joke coming. It was a good one, it was right there, it would have let all the air out of the room.

She let it go by.

"Thank you, Henrik," she said. "Yes. That's mine."

At the head of the table, Claire Morel had stood up. She went to the whiteboard. It took her a moment to find it, since nobody had wiped that corner in six months. It still said *client backoff,* and behind it, in blue, it said *Thierry.* She picked up the sponge.

She wrote it in capital letters. She even remembered the accent.

* * *

It smelled of rubber and talcum powder, and a little of coffee.

The studio was in a back courtyard in Geneva, one flight up. It had tall windows and a stove. There were long racks of black, and in between a bit of red and one single dress in bottle green, and everything had a shine on it like still water. Zoé had already had her hands on all of it. She had learned that you glued it and did not sew it, that it hated copper, and that you should never, ever, go near it with hand cream. It was the last Saturday in January. The splint had been in a drawer for three days.

"So, then," said the seamstress. She was called Mireille. She was sixty or so, with silver glasses and a cardigan, and could have been anyone's favorite aunt. "Down to your underwear, my dear, and up you go. Over there, in front of the mirror."

There was a little round platform. Zoé climbed onto it. It was warm in the room, and Diane was sitting on a stool beside her and had put out a hand to help her up. She was happy. She had been looking forward to this since New Year.

Then Mireille took the tape measure from around her neck.

It was yellow. It unrolled with a tiny, dry, rattling noise.

*Stomach,* it said. *Hips. Arms. Chin. Stand up straight. Stomach, stomach, stomach.*

She was wide awake, and she had her pencil ready. Zoé looked into the mirror, and there was no Zoé there anymore. There were just places. The light was too white. Someone was going to say a number now, and somebody else was going to write it down, and then they would both be silent for a moment.

She noticed her feet.

They were standing heel to heel, with the toes turned out. They had done it all by themselves. Zoé looked at them for a while. They were very polite feet.

"It's the bad kind," she said.

She said it quite loudly, in the middle of the room. Her voice was a bit thin. Nobody had asked her.

Mireille lowered the tape at once. Diane had felt it already, she was holding Zoé's hand, and it must have turned as cold as a fish. She did not jump up. She did not say *we're leaving,* and she did not say *are you sure.* She had gone pale around the nose, but she stayed where she was.

"What do you need?" she asked.

That was a proper question. Zoé closed her eyes and gave it some thought. Did she want to go home? No. She wanted that dress. She wanted it very much, that was the first kind, right through to the middle. So what was it, then? She went through it, one component at a time.

"The mirror has to go," she said. "Turn it around. And I'd like you to do it. Not her. Sorry, Mireille, you're lovely."

"But not at all," said Mireille.

"And no numbers. Write them down, but don't say them. I don't want to know them. Not even if they're good."

"All right," said Diane. She breathed out. "Anything else?"

Zoé listened to the back of the room once more. "I'd like a biscuit," she said.

They turned the mirror to the wall. There was shortbread. And Diane hung the yellow tape around her neck, like a tailor, and pushed up the sleeves of her cream sweater, and knelt down in front of her in her beautiful wide trousers, right on the floor, amid the snippets of rubber and the powder.

She began with the left ankle. She laid the tape around it, looked, and wrote something on a pad. She did not say what it was.

"This is the one with the scar," she said instead. "From the pedal of the Honda. You were so proud of that."

The tape moved upward. It was cool, and behind it came Diane's fingers, and they were warm.

"This is the leg that I will never understand." She wrote. "I've seen it next to your ear. I've thought about it in meetings with the bank."

Zoé snorted.

"Here's where I bit you in December." The tape went around her thigh, right at the top, and Diane's knuckles brushed against the inside of it, quite by accident, for rather a long time. "And here. And here you were ticklish." She rose to her knees. She put both arms around Zoé to pass the tape behind her back, and for a moment she had her cheek on her stomach. She left it there. "Here's where you laugh. It starts here, I can always feel it before I hear it." She wrote it down. "Here's where the soup goes."

"*Diane.*"

"It's a professional observation." Now she was standing. The tape was running around Zoé's back and coming together in front, across her breasts, and Diane held the ends between two fingers. She did not look at the number for very long. She looked at what was underneath, and greeted each of them with a nod. "Ladies," she said. "We've met."

And that was the end of Zoé's composure. She laughed until the platform wobbled. She was hot all over by now, from her ears down to her knees, and between her legs, she was embarrassingly wet. She had been touched from top to bottom, and there was not a place on her that had been too much or not enough. They had all just had a story.

Mireille had remembered something urgent in the back room. You could hear her running water with great determination.

"Finished," said Diane softly. She tore off the page, folded it twice, and put it in her own pocket. Her eyes were green right to the edge. "How is it now?"

Zoé looked down. She was standing there on two feet. They were side by side, and they pointed to the front, in the direction in which she was going anyway.

"First kind," she said.

* * *

It was finished on a Friday in the middle of February, and it took them half an hour to get her into it.

They had eaten beforehand. It had been gratin. By the time the first leg was in, everything was covered in talcum powder, including the lamp and Diane's eyebrows. Zoé had fallen over twice. Once, she had been stuck with one arm in and one arm out, folded up like a camping chair, and had laughed so hard that Diane had to sit down on the bed. "Don't pull!" she had panted. "*Stroke* it! It's not a sack of cement!" It squeaked. It smelled like a brand-new bicycle.

It had long sleeves, a high collar, and a narrow skirt down to the knee. It was as black as a night without any stars.

"Hold still now," said Diane.

She was standing behind her. The zipper was at the back, and she drew it up, slowly, over the bottom of her spine, and between her shoulder blades, up to the nape of her neck. With every centimeter, it closed in on her. When it got to the top, there was a small click.

Zoé stopped laughing.

It was everywhere. The jacket had held her from the outside, and the rope had held her in lines, and the corset had held her in the middle. This held all of her, from the throat to the knees, evenly, without a gap. It was cool, and then it was as warm as she was. It moved when she breathed. There was no place anywhere where she stopped and had to pay attention. She ended exactly there, and somebody had drawn a firm black line around it.

She listened. She went all the way to the back.

Not a sound.

"Zoé?" said Diane. "How is it now?"

"Quiet," said Zoé. Her eyes had filled. "It's so quiet. Oh, please do something. I'm going to burst."

Diane had put on her gloves. She polished her first. She rubbed something clear and slick between her leather palms and went over the whole of her, over her shoulders, down her back, and around her ass, in long, slow strokes, until it all gleamed like wet stone. Zoé could feel every finger. She could feel it *more* than on bare skin. It went right through and spread out underneath. When Diane's hands slid around to the front and closed over her tits, and the thumbs circled over two hard points under all that shine, she had to hold on to the bedpost.

"You're squeaking," said Diane into her ear.

"That's the *dress.*"

"That was not the dress."

She pulled off the gloves and dropped them on the chair, and there they stayed. She wiped her hands. Then she laid Zoé on the bed, on her back, and took up the rope. It was new, black this time. She held it up, so that Zoé could see it, and waited.

"Yes," said Zoé. She thought it over properly. The hand was healed. She had slept well. It was a Friday, and nobody was on call. "I want to. Do you?"

"I'm a little scared," said Diane.

"The same day," said Zoé. "Well done. Are you too scared?"

"No. The right amount."

There was a kitchen timer on the nightstand, next to the scissors. It was shaped like an egg. Diane wound it up.

She tied Zoé's wrists in front, with a lot of room, and fastened them to the bed above her head. She folded the narrow skirt up over her hips, one shiny turn at a time. She put a rope around each knee, and drew them apart and up, as far as they would go, and that was very far. Then she stood back and just looked. There was all that gleaming, closed-up black, and in the midst of it, there was Zoé's pussy, pink, naked, and soaking wet.

"I'll never get any work done again," said Diane.

She let her wait. Zoé had been hoping that she would. She stroked her and teased her with one bare finger, up and down, around and around, and took it away, and brought it back. She bent down and bit her in the thigh, just above the rope. "Which kind?" "*First!*" She licked her clit with the very tip of her tongue, until Zoé was straining at the ropes from both ends and could not move by so much as an inch, held by the black, held by the knots, held by that voice. "Not yet. You can take a bit more. Look at me."

The egg rang.

Diane sat up at once. She wiped her mouth and pressed one finger after the other. "Right?"

"Warm."

"Left?"

Zoé paid attention. She was a long way down by now, and it was lovely there. Everything was humming. It would have been so easy to miss it. It was hardly there at all, it was something small and familiar, way up at the end of her arm. It was sitting there very quietly, and it was hoping that she would not say anything.

*Oh, it's you,* she thought. *No.*

"Left hand," said Zoé. "Tingles."

There was no drama about it. Diane reached up. There was a tug, and one loop came loose, and the blood ran back into her fingers, warm and prickling. Diane took the hand in both of hers. She rubbed it until it was rosy. Then she kissed it, in the middle of the palm, and stayed there for a moment with her eyes shut.

"Better?"

"Better. It's gone." Zoé wiggled all five of them. She felt about ten meters tall. "Leave that one out. And go *on!*"

So Diane went on. She wound up the egg again first. Then she pushed two fingers into her, and then three, and put her mouth back on her, and this time she did not stop. Zoé had one hand tied and one hand free, and the free one was in Diane's hair, ruining those braids beyond all hope. She came with a scream, inside her tight black skin, and it had nowhere to go, it ran up and down in her, from her throat to her knees and back again, and she felt every bit of it. Diane held her there and gave her another one. She was still trembling when Diane pulled up her own skirt and knelt over her, and she put out her tongue and her free hand, and made the most elegant woman in the whole of the Pays de Gex forget how to say anything at all.

The egg rang twice more. Everything was warm.

It took them another half hour to get her out again. After that she was put under the heavy blanket, and was given an orange.

*Hm?* said somebody at the back, after a good long while, very sleepily. *What? Shoulders.*

*It's all right,* thought Zoé. *Go back to sleep.*

* * *

"It's really turned out magnificently," said Monsieur Berthod. "Better than I dared hope. And so, naturally, one had been thinking about a new figure."

He wrote it on a slip of paper and pushed it across to her. He did not quite look at her as he did it. It was the last Saturday in February, almost three months later than planned, and they were sitting at a folding table in the empty apartment on the ground floor. It smelled of paint. Outside, there was pale sun on the snow.

Zoé read the figure. She was wearing the dark blue skirt and the white blouse, and she had put her gloves on for it. Diane had stayed at home. "I work for him," she had said. "And you don't need me." She had been cleaning the oven when Zoé left, and she never cleaned the oven.

She opened her bag and took out a folder. She laid it on the table and straightened it.

"My lease is still running," said Zoé. "So the rent goes up once a year with the index. For the improvements, we would both have had to sign something, and before you started. Nobody asked me." She let that stand for a moment. "But I'd sign for this."

She pushed a slip of paper across, too. She had calculated it. It was a bit more than before. It was fair. You could even see why.

Then she stopped talking.

There were so many reasons. There were eleven pages of them in the folder, with colored tabs. She had read the law, all of it, and it had been surprisingly exciting. She could have told him about the articles, and the energy classes, and the ruling from Lyon. She took hold of the tip of her left middle finger and began to pull off her glove.

Berthod looked at the glove. He looked at the folder. He got out his handkerchief, although it was not warm.

"Well," he said. "Yes. I suppose that would also be. Hm." He sighed. He really was not a bad person. "You were always a very pleasant tenant, mademoiselle. And you come back whenever you like."

"Thank you," said Zoé, and put her glove back on.

On the stairs she met the woman from the second floor, the one with the television. She was called Madame Kaya. They had lived in the same house for almost a year, and Zoé had never known that. She was holding an envelope from the owner in her hand and looked as if she had not slept.

"Is it about the rent?" said Zoé. "Don't sign anything yet. Here." She opened the bag again. She had made six copies. "The yellow tabs are the important ones. There's one for the gentleman with the trumpet, too. If you have any questions, I'm very good at explaining."

* * *

It was nineteen degrees, and it was perfectly silent.

Zoé stood in the middle of her apartment. The walls were white. The floorboards had been sanded, and they turned out to be the color of honey. Portugal was gone, and Lisbon with it. At the back, where the wardrobe had stood, there was a glass door now, and behind it, on its own steel legs, was a balcony with room for two chairs. She laid her palm against the slope of the ceiling. There were twenty-two centimeters of wood fiber behind it. In summer, the heat would set off in the morning, and it would not arrive until everyone was asleep and the windows were open. She had done that. She was in there.

You could hardly hear the heat pump. It was only a hum, somewhere far below, like someone who is drawing and does not know it.

She would hang the big screen over there. There would be nothing on it. It would be the most boring graph in France.

She sat down on the floor. It was the same place where she had been lying in July. She took off her gloves, and imagined it, honestly, one thing after another, the way you test something that has to carry weight. She would live here. She would wake up under that skylight when the sun came in. She would have breakfast on the balcony, porridge, an apple, because she knew how that worked now. She would play the violin at eleven at night, and quarrel with the trumpet. The yellow car would stand in the yard, and the roof would charge it. On Wednesdays, she would be invited to stew. She would forget a meal now and then, and she would make a terrible joke, and she would notice it.

It would work. She turned it this way and that, and it held. She would not go under here. She would sleep well, and she would not be unhappy. She did not need anybody for a roof, or for food, or for the quiet.

It was a really good apartment.

In the glass of the balcony door sat a small woman in a white blouse, with her knees drawn up and her back quite round.

*Shoulders,* it said.

"I know," said Zoé. She said it quite kindly. They had been together for a long time, the two of them.

She stayed sitting the way she was.

* * *

There was a light on over the stove when she got home. It smelled of thyme.

Aoife was standing at the counter in the blue dress with the little white dots. She was singing along with the radio and doing something violent to a chicken. The second drawer from the top was a disgrace. Next to the window, the violin lay on the sideboard, where it had been living for a while now. At the end of the long table sat Diane, with a book open in front of her. It was Ruskin. She was holding it upside down.

"How was it?" she asked.

"He dabbed," said Zoé.

"And the apartment?"

"It's perfect. You did it really well. You can't hear a thing. The floor's like honey, and there's a balcony. I could live there."

"Yes," said Diane. She turned the book the right way up, very carefully. "That's what it was built for."

Zoé put her hand in her coat pocket. She laid two keys on the table, next to each other. One was new and still had a tag on it. The other one was an ordinary flat door key, and it had got a bit shiny by now.

"I thought about it with a clear head," she said. "I sat on the floor there and tried it out. I'd be fine. I'd eat, and I'd sleep. I don't need this. I wanted to know that first, because otherwise it doesn't count." She put a finger on the new key and pushed it away from her, across the wood, right to the other side. "I'm giving notice on Monday."

Then she took the other one, the one for the room at the end of the hall, with the desk, and the six sockets, and the door that nobody came through without knocking. She closed her hand around it, and put it back in her pocket.

"I'm keeping this one," she said. "And I'll go on paying for it, now that Berthod's stopped. I've made a contract. You can propose changes." She had to take a breath. Her heart was hammering, and it was going to look magnificent on the graph. "I don't need supervision, Diane. I'd like some, please."

Diane did not say anything. She had stood up. She had gone to the window, and was looking out into the dark, where there was nothing whatsoever to be seen, and had her back to them, very straight. It took a while. Then she put up a hand and wiped it across her eyes, first one side and then the other.

"Which kind?" she asked the window.

"The first," said Zoé. "Obviously."

Diane turned around. Her eyes were very green, and a bit red at the edges.

"Then come here," she said. "Ma petite."

She had never called her that before. It had slipped out, by the look of it, and she seemed ready to take it back. *Little one.* Zoé waited for it to hurt. She had once worked terribly hard at being little. But it did not have anything to do with kilos. The important word was the first one. It meant *mine*.

She went. She stopped in front of Diane, so close that she could feel how warm she was, and there was a word on her tongue as well. It had been almost the first one that she had ever written to her, in July, at night, to a stranger who might know something about roofs. *Dear Madame Dufer.* There had been another Madame once, a long time ago. Nobody had asked Zoé if she wanted that one.

She tried it out. She left off the surname.

"Yes, Madame," she said.

Somebody on the radio was singing about the sea. Diane had opened her mouth, and nothing came out. A blush was climbing up out of the collar of her blouse, slowly, all the way to the roots of her hair.

"You don't have to call me that," she said at last.

"I know," said Zoé. "That's why it's so good."

And then she was being held, very tightly, with her nose in dark gold hair, and it was a while before either of them said anything sensible.

"Well, *I'm* not calling her that," said Aoife. She blew her nose on the tea towel and turned up the radio as loud as it would go.

* * *

"Half an hour," said Aoife. "It was half an hour ten minutes ago, too. Don't look at me, talk to the chicken."

Zoé was lying on the gray sofa with her feet in Diane's lap. She had taken off the skirt, and was wearing Diane's old sweater and thick socks. Diane was reading. She had one hand around Zoé's ankle, and now and then she pressed it, without looking up. Outside, it had begun to thaw, and it was dripping from the roof.

It was a wonderful evening. Zoé felt light, and quick, and extremely witty. Everything seemed to be connected to everything else. She had been bursting with it for quite some time now. She held her phone above her face.

*I'm on a roll,* she typed, *but it's not very well b*

Her thumb stopped.

She looked at it. She read it through from the beginning.

Lunch. There had been the folder, and then there had been Berthod, and then the stairs, and the floor, and the keys. Had there been lunch?

She started to laugh. It came from quite far down. Diane raised her head from her book, and Zoé shook hers, and waved it away, and deleted the line, one letter at a time.

Then she put away the phone, swung her feet onto the floor, and went to get a banana.
