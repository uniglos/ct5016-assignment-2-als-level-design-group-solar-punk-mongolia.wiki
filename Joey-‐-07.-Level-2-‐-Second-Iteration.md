## Start

In the first iteration, only the first half of the level had been blocked out, for the second iteration, it is important to have a complete block out of the entire level. This is especially important to the story aspect of the level which takes place in the city area.

Coming out from the sewers, the player faces a tight alleyway and at the end of the alleyway, the player will come across a patrol of solarists. Forcing the player to find an alternative route to their hideout. This length of alley serves to show the player the tight, dirty conditions of the city, the single length also keeps them directed to where they have to go. The barricade before the patrol allows the player a moment to stay hidden and take the time to get a better grasp of the situation - with environmental clues and by having played the level one, they should understand the danger of the patrol and know to find an alternative route.

<img width="2068" height="765" alt="Screenshot 2026-05-12 013104" src="https://github.com/user-attachments/assets/af70e176-0f50-44ef-b730-b7c068c21a6c" />

## Split off

Doubling back, the player has two directions to choose from, giving the player choice at the beginning of the level. Following the design of the maps I previously designed, one direction leads to a length of warehouses owned by a rival gang to the player character's which will be shown by graffiti and the other leads to a yurt district. At the time of the second iteration, graffiti decals have not been made, so instead text has been used to substitute it for the time being.

<img width="2102" height="779" alt="image" src="https://github.com/user-attachments/assets/8a5cd38a-b962-411d-b39c-0299f15b11c3" />

## Alleyways

The walls of the alleyway are too tall for the player to jump over keeping the player on track. The tall and close walls also are used to replicate the claustrophobic feeling of a tight city, shadows, restricted views, etc.

## Rival Gang Entrance

The wall at the end of the alley is lower so the player can jump over it. The player is then faced with two entrances to the building in front of them, one goes through a window, the other entrance is an open back door.

<img width="2098" height="779" alt="image" src="https://github.com/user-attachments/assets/7ffa4858-0627-4e43-809a-ebc6f275012f" />

## Loading Dock

The room accessed by the back door leads to a loading dock. Boxes, a van, and conveyor belts act as cover for the player to hide behind or shoot from. Enemies are dotted around.

<img width="2094" height="771" alt="Screenshot 2026-05-14 171124" src="https://github.com/user-attachments/assets/4da2f3dd-da23-42c8-86f6-8fa63688755f" />
<img width="2097" height="777" alt="Screenshot 2026-05-14 171139" src="https://github.com/user-attachments/assets/b7e704d0-8f51-414a-8e87-f680186194de" />

## Roof Access

Upstairs, there is an open window that gives the player access to the roofs which are based around parkour gameplay allowing the player to avoid enemies for a stealth based approach

<img width="2097" height="776" alt="Screenshot 2026-05-14 171045" src="https://github.com/user-attachments/assets/50ac8387-1999-4418-9e78-2386fda0dd62" />

## Loading Bay

The loading bay has enemies on the ground and roofs guarding the area. At the end there is a parkour section connecting both routes to the open windows of a storage building

<img width="2101" height="774" alt="Screenshot 2026-05-14 171107" src="https://github.com/user-attachments/assets/260f59bc-87bd-4c04-a944-51f79c2a3957" />

## Storage Building

The storage building exit is locked forcing the player to look for an alternative exit. Above the player is a second floor door, but the ladder to get to it is broken. The room has moving boxes to be able to be pushed into creating enough verticality to escape.

<img width="2098" height="778" alt="Screenshot 2026-05-14 171203" src="https://github.com/user-attachments/assets/d0ab90c1-64ae-4f00-a9d5-11c446f78cad" />
<img width="2096" height="780" alt="Screenshot 2026-05-14 171219" src="https://github.com/user-attachments/assets/15d53ed7-2ae9-49d0-81e9-6a7f78388d21" />

## Takedowns

Because the takedowns used a line trace to detect if the player was targeting an enemy, it meant getting a takedown relied on the player to hit a precise, invisible shot impairing the stealth gameplay. To fix this, the line trace was changed to a box trace and enlarged, the box collider that the enemies had on their backs was also enlarged. The player's gun would also get holstered after a takedown, meaning they would have to pull it out again to shoot, which would add unnecessary delay in the player being able to react if caught - to fix this, the holster weapons node was broken. After these changes the takedowns are more consistent, making fully stealth-based gameplay more viable.

<img width="1245" height="462" alt="image" src="https://github.com/user-attachments/assets/9638ebc2-7576-4330-a821-8444d56e5762" />
<img width="1037" height="418" alt="image" src="https://github.com/user-attachments/assets/568276e4-0d0e-43af-9b4c-6dea0bd2b65f" />

## Current state

Going into playtest two, there are a few aspects of the level that haven't been finished. The yurt area that players were supposed to be able to go down is not ready and has had to be blocked off. No more work has been done on the house and sewer area and as well as this, the connection between the two areas has not been finished. So that feedback can still be received, the player start and pistol has been moved to the alleyway and the playtest participants can test the warehouse area.

<img width="2094" height="774" alt="Screenshot 2026-05-14 171248" src="https://github.com/user-attachments/assets/b15fe0f8-c506-4901-9050-a6223352d87d" />
<img width="2101" height="778" alt="Screenshot 2026-05-14 171635" src="https://github.com/user-attachments/assets/6255f8dd-b32e-4dc1-8aa8-c6a7ad157a7c" />
