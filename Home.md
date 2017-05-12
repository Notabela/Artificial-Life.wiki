#Version 2.0 of Artifical-Life

Artificial-Life attempts to recreate a primitive Earth, populated by plants, herbivores, and carnivores. 

The user defines their desired Earth size, and the Earth begins to simulate. Herbivores move around and eat plants. Carnivores move slightly faster than herbivores, and prefer to eat herbivores. Carnivores and Herbivores have several interactions, like the ability to give birth and die.

So far, a rough version of the program outputs the Earth as a grid in the console. Every day (cycle) is printed every few seconds. Birthing, feeding, moving, and dying have been implemented for all of the objects on the Earth (at least those that require it). Below are the default values for the respective object.

Animals (herbivores and carnivores) 

```c++
    protected static final int initialEnergy      = 3;   // initial energy of animal
    private static final double energyLostPerMove = 0.1; // energy animal loses per move

    protected static final int maxEnergy          = 5 + rand.nextInt(10 - 5 + 1);  // energy at which animal can no longer 
                                                                                      feed
    protected static final int energyGainPerFeed  = 2 + rand.nextInt(4 - 2 + 1); // energy animal gains per feed
    private static final int energyCanGiveBirth   = 4 + rand.nextInt(6 - 4 + 1);   // energy at which animal can start 
                                                                                      giving birth
    private static final int lowestCanBirthAge    = 5 + rand.nextInt(20 - 5 + 1);  // lowest age at which animal can give 
                                                                                      birth
    private static final int highestCanBirthAge   = 30 + rand.nextInt(60 - 30 + 1);  // highest age at which animal can 
                                                                                        still give birth
    protected static final int lifeExpectancy = 10 + randomNumbers.nextInt(50 - 50 + 1);
```c++

Plants only require lifeExpectancy, since they don't move or eat.

In later versions, more objects will be added to the Earth. A more natural Earth with rocks and water will be created to prevent objects from moving to freely move to every location, just like on our planet. Also, a GUI will be introduced that will display the Earth graphically and allow saving/loading Earth states.

Follow the checklist provided in the README to see what progress has been made.