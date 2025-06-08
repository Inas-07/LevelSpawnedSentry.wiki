[Optional] TextDB Localization is available on the table of contents of the wiki page, which is on the right hand side.

# Template with explanantion
```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      // name of the LSS, used to interact with LSS
      "WorldEventObjectFilter": "TEST", 


      // player offline gear DB persistent id of the sentry
      "PlayerOfflineGearDBId": 25, 


      "DimensionIndex": "Reality",
      "Position": {
        "x": 9.4,
        "y": 0,
        "z": 36.39
      },

      "Rotation": {
        "x": 0,
        "y": 0,
        "z": 0
      },

      // initial state of the sentry
      "InitialState": {
        "Enabled": true,
        "TargetEnemy": true,
        "TargetPlayer": false,
        "MarkerVisible": true, // ADDED IN 1.0.2: LSS marker visibility
        "CanRefill": true // ADDED IN 1.1.1: if player can give tool-refill to the LSS
      },

      "InitialAmmo": 80, 

      // max ammo
      "AmmoCap": 80
    } 
  ]
}
```

# Warden events for LSS interaction
```
{
  "Type": 910,

  "WorldEventObjectFilter": "TEST",

  "Enabled": true, // enable / disable sentry

  "EnemyID": 0, // If set to any value other than 0, then stop targeting enemy
                // default: 0 (will target enemy)
  
  "SustainedEventSlotIndex": 0, // If set to any value > 0, then start targeting player
                               // default: 0 (will not target player)

  "Count": 0, // If == 0, set marker to be visible, otherwise invisible

  "FogSetting": 0 // If == 0, then refillable; otherwise ( > 0 ) not refillable

}
```
