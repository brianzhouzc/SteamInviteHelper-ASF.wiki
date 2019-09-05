# Configuration
## Introduction
When you first load up the plugin without any configuration, SteamInviteHelper will add its default config options under every ASF bot's config file.

After editing the config, ASF needs to be restarted to reload the config.

## Default Config
Default config is appended to every bot's config file. You can modify them to fit your needs. The default config have the following structure:

``` json
"SteamInviteHelper":{  
   "ActionPriority":[  
      "block",
      "ignore",
      "add",
      "none"
   ],
   "PrivateProfile":{  
      "action":"block"
   },
   "SteamRepScammer":{  
      "action":"block"
   },
   "SteamLevel":[  
      {  
         "condition":"default",
         "value":-1,
         "action":"none"
      },
      {  
         "condition":"less_than",
         "value":1,
         "action":"block"
      },
      {  
         "condition":"less_than",
         "value":5,
         "action":"ignore"
      }
   ],
   "VACBanned":[  
      {  
         "condition":"default",
         "value":-1,
         "action":"none"
      },
      {  
         "condition":"more_than",
         "value":1,
         "action":"ignore"
      }
   ],
   "GameBanned":[  
      {  
         "condition":"default",
         "value":-1,
         "action":"none"
      },
      {  
         "condition":"more_than",
         "value":1,
         "action":"ignore"
      }
   ],
   "DaysSinceLastBan":[  
      {  
         "condition":"default",
         "value":-1,
         "action":"none"
      },
      {  
         "condition":"less_than",
         "value":90,
         "action":"ignore"
      }
   ],
   "CommunityBanned":{  
      "action":"none"
   },
   "EconomyBanned":{  
      "action":"none"
   },
   "ProfileName":[  
      {  
         "condition":"default",
         "value":"",
         "action":"none"
      },
      {  
         "condition":"contain",
         "value":"shittygamblingsite.com",
         "action":"ignore"
      }
   ]
}
```
___
All options are explained below:
### `ActionPriority`
This option contains a list that defines the action's priority. When multiple rules matched and produced different actions, SteamInviteHelper will execute the action that have the priority.

Example with default config: The incoming invite matches the rule *`SteamRepScammer`* which returns the action **`block`**. It also matches with the rule *`CommunityBanned`* which returns the action **`none`**. Since **`block`** have the priority over **`none`**, SteamInviteHelper will execute the action **`block`**.