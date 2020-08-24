```javascript
{
    "ConfigVersion": "5",   //Config Version do not change
    "NotificationMessageTime": 10,   // Ammount of time in seconds that the Actions notification will stay on the screen
    "NotificationColor": [ 200, 0, 200, 200 ],  // the color for the Action Notification
    "Actions": [   // A list of Actions that can be performed for the server 
        {
            "Name": "ZombieKill",   //This is the Action Name Code this should not be changed
            "Affinity": "hero",    //This is which Affinity that will be affected must be in the list of affinities in the levels config
            "SecondaryAffinity": "none",   //This is a Secondary Affinity that will be affected when this action is performed 
            "Points": 5,    //This is how much this will be added to an affinity(AKA Humanity Before)
            "NotifiyPlayer": 1    // 1 Enabled|0 Disabled  If enabled this will notify the player of how much their action has affected their Affinity/Humanity
        }, //To disable an action you can either remove it from the list or set the points to 0 and affinities to none, and disable the NotifiyPlayer
        {
            "Name": "heroSucide",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 100,
            "NotifiyPlayer": 1
        },
        {
            "Name": "banditSucide",
            "Affinity": "hero",
            "SecondaryAffinity": "none",
            "Points": 100,
            "NotifiyPlayer": 1
        },
        {
            "Name": "bambiSucide",
            "Affinity": "none",
            "SecondaryAffinity": "none",
            "Points": 0,
            "NotifiyPlayer": 0
        },
        {
            "Name": "heroVshero",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 150,
            "NotifiyPlayer": 1
        },
        {
            "Name": "heroVsbambi",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 300,
            "NotifiyPlayer": 1
        },
        {
            "Name": "heroVsbandit",
            "Affinity": "hero",
            "SecondaryAffinity": "none",
            "Points": 250,
            "NotifiyPlayer": 1
        },
        {
            "Name": "banditVshero",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 250,
            "NotifiyPlayer": 1
        },
        {
            "Name": "banditVsbambi",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 125,
            "NotifiyPlayer": 1
        },
        {
            "Name": "banditVsbandit",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 150,
            "NotifiyPlayer": 1
        },
        {
            "Name": "bambiVshero",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 250,
            "NotifiyPlayer": 1
        },
        {
            "Name": "bambiVsbambi",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 100,
            "NotifiyPlayer": 1
        },
        {
            "Name": "bambiVsbandit",
            "Affinity": "hero",
            "SecondaryAffinity": "none",
            "Points": 300,
            "NotifiyPlayer": 1
        },
        {
            "Name": "CombinationLockRaid",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 150,
            "NotifiyPlayer": 1
        },
        {
            "Name": "FencePartRaid",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 50,
            "NotifiyPlayer": 1
        },
        {
            "Name": "WatchtowerPartRaid",
            "Affinity": "bandit",
            "SecondaryAffinity": "none",
            "Points": 30,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicBandagePlayer",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 50,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicGiveBlood",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicGiveSaline",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicGiveCPR",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 75,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicFeedTetracycline",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicFeedPainkiller",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicFeedCharcoal",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicFeedVitamin",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 25,
            "NotifiyPlayer": 1
        },
        {
            "Name": "MedicSplintPlayer",
            "Affinity": "hero",
            "SecondaryAffinity": "medic",
            "Points": 75,
            "NotifiyPlayer": 1
        },
        {
            "Name": "HuntAnimal_BosTaurus_Brown",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_BosTaurus_White",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_BosTaurus_Spotted",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_BosTaurusF_Brown",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_BosTaurusF_White",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_BosTaurusF_Spotted",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CanisLupus_Grey",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CanisLupus_White",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapraHircus_Brown",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapraHircus_Black",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapraHircus_White",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapraHircusF",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapreolusCapreolus",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapreolusCapreolusF_Brown",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapreolusCapreolusF_Spotted",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CapreolusCapreolusF_White",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CervusElaphus",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_CervusElaphusF",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_GallusGallusDomesticus",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_GallusGallusDomesticusF",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_OvisAries",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_OvisAriesF",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_SusDomesticus",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_SusScrofa",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_LepusEuropaeus",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 25,
            "NotifiyPlayer": 0
        },
        {
            "Name": "HuntAnimal_UrsusArctos",
            "Affinity": "hunter",
            "SecondaryAffinity": "none",
            "Points": 200,
            "NotifiyPlayer": 0
        }
    ]
}
```