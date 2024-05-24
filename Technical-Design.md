- [See Byron's Technical designs](#Technical-designs-made-by-Byron)
## Universal Health Script
This script is used by every single object that needs health, like the player, enemy, structures or the main base.
### Damage Dealing (Universal Health)
This script gets used to damage to damage each object that are bound to categories, the Enemy, the Player, the Structure and the main base. the Enemy deals damage to the base, structures or player, the Player deals damage to enemies, and some structures can deal damage to the enemy. 
```mermaid
graph TD;
    A[Player] -->|DealDamage| B[Enemy]
    C[Structure] -->|DealDamage| D[Enemy]
    E[Enemy] -->|DealDamage| F[Player]
    E -->|DealDamage| G[Structure]
    E -->|DealDamage| H[Base]
```
 
## Technical Design: Made by Dirk ten Have
### Health Bar: 
De Healthbar wordt gebruikt samen met de universal health, wat de speler, main gebouw, andere gebouwen of enemies kunnen gebruiken, zodat ze niet bijvoorbeeld na een hit dood gaan. 
Als het HP bij de healthbar op 0 is, gaat degene die er aan is geassigned met deze healthbar dood gaat.
Verder is het ook mogelijk om een maximale HP threshold te geven aan degene die de healthbar krijgt. 
Verder als degene die de healthbar heeft damage krijgt, dan veranderd de healthbar ook met de hoeveelheid health het nog heeft.
#### Script Layout: 
![Schermafbeelding 2024-05-24 100817](https://github.com/DaanKikkert/PVB/assets/47526227/787b092f-5713-490c-983d-d1e1f755c37a)
## Structure Building: 
This script gets used when the player is on an placeholder place, where they are able to buy structures from the shop, if the player already has placed an structure on there, they can't create another structure on the same place. 
I made it all inside of one script to make it work by giving the script unto the player, I made the UI useable for everyone. 
```c#
     [SerializeField] private GameObject buildUI;
     [SerializeField] private GameObject[] structures;
        
     private bool _canBuild;
     private Transform _getTransform;
     private void Start() => buildUI.SetActive(false);
        
     private void Update()
     {
           if (Input.GetKeyDown(KeyCode.E) && _canBuild)
             buildUI.SetActive(true);
     }
        
     private void OnTriggerEnter(Collider other)
       {
           if (other.CompareTag("BuildSite"))
           {
              _getTransform = other.transform;
           if (_getTransform.childCount == 0)
              _canBuild = true;
       }
    }
    private void OnTriggerExit(Collider other)
    {
       buildUI.SetActive(false);
       _canBuild = false;
    }
```
Inside of the UI of to even build the structure, you need an button for that, and what I used to create an function to let it spawn was by using this part of the code:
```c#
     public void Build(int numberOfStructure)
     {
         _canBuild = false;
         GameObject spawnedObject = Instantiate(structures[numberOfStructure], _getTransform.position, Quaternion.identity);
         spawnedObject.transform.parent = _getTransform;
         spawnedObject.transform.localPosition += Vector3.up;
            
         buildUI.SetActive(false);
     }
```
## Structure Behaviour:
This script gets used when the enemy is close in range of the structure, the structure will then shoot at the enemy that would deplete the health. It will only target the first enemy target, and not the 2nd one that is in range for now.
So with that there are 2 states, the Search state and the Attacking state. 
```mermaid
graph TD;
    A[Structure] -->|Search State: Looking for enemy| B[Target]
    A -->|Found Target: Enemy detected| C[Attack State]
    C -->|Attack State: Shooting enemy| B
    C -->|Out Of Range or Enemy Defeated: Returning to search| A
    B -->|Out Of Range or Death| A
```
