---
title: "OPERATION HOMEBOUND — December Challenge"
date: "2026-12-14"
platform: "OSINTUK"
category: "OSINT"
summary: "A seven-challenge OSINT investigation walkthrough covering geolocation, image analysis, and open-source research."
seoDescription: "Explore the OPERATION HOMEBOUND December OSINT challenge with a detailed walkthrough of its seven fictional CTF challenges."
challengeDetails: "A fictional seven-part OSINT CTF challenge by OSINTUK."
tags: ["OSINT", "OSINTUK", "Geolocation", "CTF"]
flag: "osintuk{stratford}"
references: []
draft: false
---
# OPERATION HOMEBOUND — December Challenge


**Challenge 1: Mind the Gap**

This is a fictional scenario. All names are made up for this CTF. Please do not contact any of the people, venues or organisations involved.

It’s Tuesday 24 November. Andrea lives alone in Alicante and is always off travelling somewhere. On Friday 20 November she told her sister, Lucía, that she was heading to an event to meet some friends, and would be back on Sunday.

Nobody has heard from her since Sunday morning, and on Monday she didn’t turn up for work. Lucía lives hours away and has reported her missing. Officers knocked at Andrea’s flat but got no answer, and with nothing else to go on, they’ve logged it as low risk. Lucía doesn’t know where Andrea went, who the friends are or how to reach them, and no airline will tell her anything.

Andrea always said that if she ever went missing, you’re the one she’d want looking. Lucía has sent you every photo and message Andrea sent her over the weekend.

“I don’t even know what country she’s in. Please, anything you can find.”

Lucía

Andrea’s first message arrived at 14:36 on Friday: this photo and “¡Ya estoy aquí!”

Task: Which station was this photo taken at?

Answer format:
- Use the osintuk{answer} format.
- Not case sensitive.
- Replace spaces with underscores.
- e.g. osintuk{oshamambe}

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/f36dbfd1-4281-40b6-b412-9f453b2eb572" />


In this challenge image, I looked closely and noticed 2 things which helped me to geo-locate this station.

1. A man holding primark shoping bag.
2. Jubliee Line written on the train.
  <img width="600" height="808" alt="image" src="https://github.com/user-attachments/assets/1f2b2f0d-7c2c-41aa-b481-c6d0aac072e8" />
 

I searched for the primark store near jubliee line and found the list of some stations.

<img width="848" height="416" alt="image" src="https://github.com/user-attachments/assets/a5ef1a22-4367-4b79-8426-c7c568404aa2" />


List of primark store near jubliee line.
I checked the first station i.e Stratford station and opened the street view of the station. All the things visible in the challenge image is same as in street view.

<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/94e1f479-4157-4941-8ac8-094e722392ac" />


`FLAG: osintuk{stratford}`

**Challenge 2: Room With a View**

Later that afternoon, Andrea sent this with “Vistas desde la habitación 😍”

Task: Where was Andrea staying?

Answer format:
- Place a pin on the map.

<img width="1100" height="810" alt="image" src="https://github.com/user-attachments/assets/2e9d8fe3-6cca-48b7-8702-4df4597209ac" />


I reverse searched this image on google lens and found the name of the location.

<img width="1100" height="491" alt="image" src="https://github.com/user-attachments/assets/1b05744c-3753-418a-bfcf-3704f755e2fb" />


<img width="756" height="871" alt="image" src="https://github.com/user-attachments/assets/a79b03f3-e3d7-4ec5-ae75-5f817590b0fb" />


Then I serched it on google maps and after matching the surrounding, I found the exact location of the image.

<img width="1100" height="691" alt="image" src="https://github.com/user-attachments/assets/2e96afec-fd3d-425f-b9ef-908cb7334e73" />


`FLAG: 51.5004857225,-0.1072955855`

**Challenge 3: Going Up**

Hotels won’t share anything about their guests, so everything we know about Andrea’s stay has to come from what she sent.

Task: Which floor was Andrea’s room on?

Answer format:
- Use the osintuk{answer} format.
- Numbers only.
- e.g. osintuk{42}

We already know the name of the hotel that is Travelodge London Central Waterloo. I checked the total number of floors in this hotel and found that they have 5 floors.

And the image is taken from the top most floor so I tried 5 as answer but it was incorrect. Then I thought if hotel has more floors…I decided to check the review on tripadvisor.

I searched 9th floor in reviews section but there is no result, then I searched for 8th floor and there are many reviews which verify that hotel has 8 floors.

<img width="1036" height="771" alt="image" src="https://github.com/user-attachments/assets/e9648105-965d-4a35-aa94-274190421e10" />


`FLAG: osintuk{8}`

**Challenge 4: Dress Code Applies**

On Saturday morning, Andrea sent this photo with “¡Ya estamos! El evento es aquí.”

Task: What is the domain of the organisation that hosted the event on Saturday the 21st?

Answer format:
- Use the osintuk{answer} format.
- Not case sensitive.
- Domain only, without https:// or www.
- e.g. osintuk{example.com}

<img width="1012" height="787" alt="image" src="https://github.com/user-attachments/assets/987720b3-9cf9-4d81-b3ec-0896fa8665fa" />


This image is from ‘union jack club’. Now we need to find the domain of the event organizer.

<img width="1100" height="575" alt="image" src="https://github.com/user-attachments/assets/0459f032-c23a-40a8-a217-ba2da02002a0" />


I searched for the event in union jack club on 21st november 2026 and found a website which has hosted the event on that date.

<img width="950" height="757" alt="image" src="https://github.com/user-attachments/assets/2aea094f-174b-41e0-bf3b-10c7f01aad30" />


<img width="1024" height="512" alt="image" src="https://github.com/user-attachments/assets/ab3487c9-a277-4fb1-837b-34d43e82884a" />


Invitation Card.
`FLAG: osintuk{wapi.org}`

**Challenge 5: Small Talk**

Reminder: this story is fictional. The speakers aren’t involved and have no special information, so please don’t contact them.

Later on Saturday, Andrea messaged: “¡Acabo de hablar con la última ponente, la del pódcast!” If they spoke at the event, she saw Andrea on Saturday.

Task: Who was the speaker Andrea talked to?

Answer format:
- Use the osintuk{answer} format.
- Not case sensitive.
- Replace spaces with underscores.
- e.g. osintuk{john_smith}

I searched for the list of speakers in that event and found the list of all the speakers on the official website. And I found the speaker who is talking about the podcast.

<img width="915" height="602" alt="image" src="https://github.com/user-attachments/assets/117eda01-13be-4dc1-834c-2b1497051546" />


`FLAG: osintuk{Vicky_Baker}`

**Challenge 6: Made It x**

At 06:16 on Sunday, Andrea sent this photo with “¡El autobús ya sale! Nos vemos luego x”

Task: Where was this photo taken?

Answer format:
- Place a pin on the map.

<img width="1100" height="1467" alt="image" src="https://github.com/user-attachments/assets/9864ee7f-ed9b-494b-ae4d-abb98bcb27c6" />

In this image I can notice that bus is going towards Stansted Airport with route number A9.

And inside the bus there is a display with some information regarding routes.

- The tiny blue clock above the screen: Right above the monitor, the digital clock shows 06:16, confirming it matches the exact time Andrea sent the message.
- The top line inside the screen: Shows the route icon on the left (A9) and the route direction heading toward Stansted Airport.
-The big middle text (the biggest clue): Even though it is slightly out of focus, you can clearly see the layout: a word, a longer word in brackets, a dash, and another word — London (Stratford) - Montfichet. Compare that against the other A9 stops (like Whitechapel, Bow, or Canary Wharf) and only Stratford - Montfichet fits those letter shapes and lengths.
-The bottom bar: On the bottom left, there is a dark box that says Departs followed by a white box with the scheduled time (06:15), and a red bar on the right.
Now, I have to route name and already know where the bus was going. I decided to check the timetables of the buses running on A9 route.

And found the exact bus which arrives at London (Stratford) at 6:06 and departs at 6:15. which matches the screen and explains why Andrea texted “The bus is leaving now!” at 06:16 (just one minute past departure time).

<img width="1100" height="496" alt="image" src="https://github.com/user-attachments/assets/701ee9d5-1c6b-4c77-881a-25f39af08cc4" />


I searched the station name on google maps and found the exact spot.

<img width="1100" height="504" alt="image" src="https://github.com/user-attachments/assets/5bf00fb6-c46c-4cb7-9a3f-c0fe60900bb1" />


`FLAG: 51.5441330780,-0.0040403891`

**Challenge 7: Final Boarding Call**

Andrea’s last message came at 08:52 on Sunday: this photo, and nothing since. Lucía wants to give the police one solid lead: the flight Andrea was due to be on. It decides whether they start looking in England or in Spain.

Task: What is the flight number of the flight Andrea was due to fly home to Alicante on?

Answer format:
- Use the osintuk{answer} format.
- Not case sensitive.
- No spaces.
- e.g. osintuk{qq0001}

<img width="1100" height="1467" alt="image" src="https://github.com/user-attachments/assets/054e88a8-044f-4418-818e-5500e9adff3e" />

In the given task image we can see the flight callsign on the tail part. i.e G-DRTU.

Now, I checked the previous flight from London Stansted to alicante and found a flight on 22 November, 2026.

<img width="1100" height="501" alt="image" src="https://github.com/user-attachments/assets/57fea000-0f61-4d9d-9dcc-d9a6492ea3ea" />

`FLAG: osintuk{LS1411}`

And that’s a wrap! 🎯 Another challenge down, another flag captured, and a few brain cells lost in the process. 💀 If you enjoyed the writeup, don’t forget to leave some claps 👏 and share it with your fellow CTF enthusiasts. If you spot any mistakes or have questions, feel free to reach out to me on Discord or Instagram. I’m always happy to discuss!

Until the next hunt, keep hacking, keep learning, and may your flags be valid on the first try (unlike mine sometimes). 😂

GGs! — ShadowRoot | FL4GHUN73RS ⚡

📩 Discord: @shadowroot5
📸 Instagram: @shadowroot._
