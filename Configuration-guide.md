# Руководство по настройке

Для начала вам необходимо добавить свой SteamID в конфиг администратора, чтобы получить доступ к дополнительным командам (вводимым в игровой чат) и возможностям этого мода. Например, чтобы иметь возможность перезагрузить конфиг мода без перезапуска сервера или получить в чате информацию об уроне, полученном зомби/животным/выжившим. Также в случае ошибок в файле конфигурации вы как администратор получите сообщение об этом в игровом чате при входе на сервер. Узнайте больше о том, как это сделать [здесь](Description#Привилегии-и-команды-администратора).

[здесь](Description#Файл-конфигурации) вы можете найти информацию о файле конфигурации мода, его расположении, нюансах его настройки, возможных ошибках и причинах игнорирования параметров конфигурации, а также нюансах обновления на новую версию.

Если вы изменили параметр и хотите вернуть его обратно, не удаляя текущий файл конфигурации, вы можете проверить текущий файл конфигурации со значениями по умолчанию [здесь](Default-configuration-file). Он обновляется после каждого обновления модификации.

Теперь что касается его конфигурации...

Прежде всего, важно понимать, что параметр ⚠ **ЛЮБОЙ** ⚠ _Zombies.*_ (за исключением списков конфигурации _Zombies.Groups_, _Zombies.CustomIrritants_ и _Zombies.ThrowingProjectiles_) можно настроить для различных типов зомби, а некоторые параметры также настраиваются для животных и выживших, как обычно указано в описании параметра.

Инструкции по настройке параметров для разных типов зомби можно найти [здесь](Description#Параметры-конфигурации).

Далее я просто предоставлю описания функций и механики, присутствующих в модификации, и ссылки на параметры, используемые для настройки этих функций.

По умолчанию, большинство этих функций включены (если не указано иное) и сбалансированы для хардкорного геймплея. Нет необходимости вручную включать или отключать их, если только конкретная механика не соответствует вашим предпочтениям.

* Настройки для взлома дверей, взлома дверей, запрета на взлом определенных дверей и т. д. контролируются параметрами _Zombies.BreakingDoors*_. ⚠️ Если на вашем сервере используются пользовательские двери, открываемые ключ-картами, обязательно прочитайте [this FAQ item](FAQ#Двери-карты-ключей-могут-быть-открыты-с-использованием-функции-тихого-открытия-двери-и-также-могут-быть-выломаны-зараженными-как-это-исправить).
    * [Zombies.BreakingDoors*](Description#zombiesbreakingdoorshandlerisactive)
* При попытке открыть дверь, разрушенную инфицированными, игрок получает информационное сообщение. С помощью этого параметра вы можете настроить тип этого сообщения (всплывающее уведомление, внутриигровой чат, отключить сообщение):
    * [Players.DestroyedDoorNotificationType](Description#playersdestroyeddoornotificationtype)
* Здоровье зомби (отдельная настройка для здоровья ног), а также защита зомби от игроков, транспортных средств и взрывов для различных частей тела, настраиваются с помощью этих параметров.
    * [Zombies.DamageToZombie*](Description#zombiesdamagetozombiehandlerisactive)
* Инфицированные и животные в этом моделе имеют кровеносную систему, что означает, что они могут умереть от потери крови при ранении. С помощью этих параметров вы можете настроить различные аспекты кровеносной системы, такие как объем крови, тяжесть кровотечения, скорость регенерации. Вы также можете отключить брызги крови, когда существа получают урон, или отключить следы крови, которые раненые существа оставляют на земле. Кроме того, если у ваших клиентов возникают проблемы с производительностью из-за большого количества частиц крови, существуют параметры сервера, которые позволяют глобально настроить ограничение на количество частиц и их продолжительность для всех клиентов (_BloodParticlesLimit_, _BloodParticleDurationSeconds_). В идеале эти настройки должны были быть перенесены клиенту, но так как я слишком ленив, чтобы создать интерфейс, я этого не сделал. Если интересно, вы можете прочитать о том, как работает система крови для инфицированных и животных [здесь](FAQ#Как-работает-система-крови-и-кровотечения). ⚠️  Если на вашем сервере есть мутанты или боссы, прочитайте [это](FAQ#Сильные-боссы-и-мутанты-на-моем-сервере-умирают-от-кровотечения-как-это-настроить).
    * [Zombies.Blood*](Description#zombiesbloodhandlerisactive)
    * [BloodParticlesLimit](Description#bloodparticleslimit)
    * [BloodParticleDurationSeconds](Description#bloodparticledurationseconds)
* Когда инфицированные получают урон попаданий в руки или ноги, они получают различные дебаффы в зависимости от конечности. Эти настройки позволяют вам настраивать силу дебаффов для поврежденных конечностей инфицированных, а также появление инфицированных с уже поврежденными конечностями. Если вам интересно, как работает система инфицированных травм и дебаффов, вы можете прочитать об этом [здесь](FAQ#how-does-the-injury-and-debuff-system-work). ⚠️ Если у вас есть мутанты или боссы на вашем сервере, прочитайте ['это'](FAQ#Сильные-боссы-и-мутанты-на-моем-сервере-получают-дебаффы-атаки-и-скорости-от-урона-как-это-настроить).
    * [Zombies.InjuryHandler*](Description#zombiesinjuryhandlerisactive)
* Settings for infected damage upon falling from height.
    * [Zombies.FallHandler*](Description#zombiesfallhandlerisactive)
* Infected in close combat have become slightly smarter.
Now they recklessly rush only towards the player who has turned their back to them.
However, if the player is facing them directly, the infected analyze the threat and may slow down at a certain moment, thereby dodging a powerful blow.
This will create significant problems for those accustomed to killing infected with a precise head strike as they approach, already reflexively sensing when to strike.
Now battles will become less predictable and more intense, as even a single infected under certain circumstances can inflict damage regardless of the player's experience and level of preparation in close combat.
Using the following parameters, you can adjust the infected slow chance and cooldown, or disable this mechanic altogether.
    * [Zombies.MeleeAttacksDodge*](Description#zombiesmeleeattacksdodgehandlerisactive)
* In this modification, there is a mechanic that allows infected to jump toward players when approaching them, attempting to stun. This adds extra challenges in dealing with the infected, as they gain an attack that always stuns the player while bringing the infected right up close.
Using the following parameters, you can adjust the jump probability and cooldown, or disable this mechanic altogether.
    * [Zombies.JumpAttack*](Description#zombiesjumpattackhandlerisactive)
* Settings for various types of damage (health, shock, stamina, bleeding) inflicted by zombies on players.
    * [Zombies.DamageToPlayer*](Description#zombiesdamagetoplayerhandlerisactive)
* The ability for infected to attack unconscious players (by default, this option is enabled, meaning they will attack unconscious players).
    * [Zombies.AttackPlayersUnconscious](Description#zombiesattackplayersunconscious)
* When hit by zombies, the player may become stunned (animation is interrupted, for about a second they cannot do anything, and they may also be pushed back and potentially fall from their elevated position). These parameters can be used to adjust the chance or disable this mechanic altogether.
    * [Zombies.StunToPlayer*](Description#zombiesstuntoplayerchancepercent)
* If you need the weapon to be knocked out of the player's hands with a certain chance when they receive damage from a creature, use these parameters. By default, these chances are set to 0%, meaning creatures do not knock weapons out of the character's hands. Do not confuse these parameters with parameter [Zombies.PainToPlayerArms*DisarmMultiplier](Description#zombiespaintoplayerarmsdisarmmultiplier), which depends on the Inedia pain system and only works when the hands are damaged.
    * [Zombies.DisarmToPlayer*ChancePercent](Description#zombiesdisarmtoplayerchancepercent)
* When receiving damage from infected or animals - with a certain probability and under specific conditions, players may acquire agents of various diseases. Using these parameters, you can configure which agents are transmitted, the amount of agents transmitted, the transmission probability, and much more. Or you can completely disable this mechanic by setting parameter _Zombies.DiseasesToPlayerHandlerIsActive_ to "0". For further details, refer to the parameter descriptions.
    * [Zombies.DiseasesToPlayerHandlerIsActive](Description#zombiesdiseasestoplayerhandlerisactive)
    * [Zombies.DiseasesToPlayerAgents](Description#zombiesdiseasestoplayeragents)
* Characters have a pain mechanic. That is, when taking damage to limbs, they will receive various debuffs depending on the limb and the extent of its damage. These are debuffs such as reduced movement speed, decreased attack speed, stamina depletion, and disarming items from the player's arms, depending on the type of damaged limb. These debuffs also activated from player and animal damage, it's enabled by default, and if you're not satisfied with that, it can be individually disabled for players, zombies, or both. This mod also introduces a system of fractures, deep wounds, and gunshot injuries for each limb, as well as internal bleeding. If you want to completely disable the pain system, set the parameter _Players.PainSystemIsActive_ to "0". If for any reason you want to disable other systems, you can set _Players.LimbsBreakSystemIsActive_, _Players.LimbsDeepWoundSystemIsActive_, _Players.LimbsBulletSystemIsActive_, or _Players.InternalBleedingSystemIsActive_ to "0". Additionally, you can disable these systems for individual body parts separately. It is also possible to adjust the chance of fractures and deep wounds for each type of creature individually using the parameters _Zombies.PainToPlayerLimbsBreakChancesMultiplier_ and _Zombies.PainToPlayerLimbsDeepWoundChancesMultiplier_. Also, in case you're wondering, you can read more about the pain mechanic itself [здесь](Inedia-Pain-system-guide). You can also read about the medical system affecting pain and injuries introduced by this mod [здесь](Inedia-Medicine-guide).
    * [Zombies.PainToPlayer*](Description#zombiespaintoplayerhandlerisactive)
    * [Zombies.PainToPlayerLimbsBreakChancesMultiplier](Description#zombiespaintoplayerlimbsbreakchancesmultiplier)
    * [Zombies.PainToPlayerLimbsDeepWoundChancesMultiplier](Description#zombiespaintoplayerlimbsdeepwoundchancesmultiplier)
    * [Players.PainSystemIsActive](Description#playerspainsystemisactive)
    * [Players.LimbsBreakSystemIsActive](Description#playerslimbsbreaksystemisactive)
    * [Players.LimbsDeepWoundSystemIsActive](Description#playerslimbsdeepwoundsystemisactive)
    * [Players.LimbsBulletSystemIsActive](Description#playerslimbsbulletsystemisactive)
    * [Players.InternalBleedingSystemIsActive](Description#playersinternalbleedingsystemisactive)
* Settings for jumping infected up and down (уou can configure the maximum jump height, jump frequency, and jump chance).
Also, please note that there is a parameter _Zombies.StuckJumpHandlerIsActive_ that allows infected to jump towards the player while attempting to escape from a stuck position. This parameter is independent of the up and down jump handlers and must be disabled separately.
    * [Zombies.UpJump*](Description#zombiesupjumphandlerisactive)
    * [Zombies.DownJump*](Description#zombiesdownjumphandlerisactive)
    * [Zombies.StuckJumpHandlerIsActive](Description#zombiesstuckjumphandlerisactive)
* In this modification, infected have the ability to throw projectiles at players. Similarly, players can throw projectiles at infected and animals. Below are the settings related to this mechanic. You can also refer to the [FAQ section](FAQ#how-to-configure-the-projectiles-throwing-system) for configuring this mechanic.
    * [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles)
    * [Zombies.ThrowingProjectilesHandler*](Description#zombiesthrowingprojectileshandlerisactive)
* If, for some reason, you are not satisfied with the projectile throwing mechanics or jumping mechanics, this modification offers another mechanic that prevents players from killing infected while sitting on obstacles without consequences. This is the mechanic of ranged attacks, whereby infected will reach out to attack the player at approximately the same distance at which the player reaches them. By default, it is turned off, but you can enable it, adjust the radius, obstacle height, or leave the parameters at their default values.
    * [Zombies.RangeAttacksHandler*](Description#zombiesrangeattackshandlerisactive)
* With these parameters, you can adjust how zombies are attracted by the screams of other zombies.
    * [Zombies.Scream*](Description#zombiesscreamhandlerisactive)
* Adjusting the zombie movement speed in different modes.
    * [Zombies.Speed*](Description#zombiesspeedhandlerisactive)
* Settings for infected smell perception, as well as other mechanics related to smells.
    * [Zombies.Smells*](Description#zombiessmellshandlerisactive)
* The ability for infected to attack animals. If your server features custom animals and you want to flexibly configure their friendship with the infected, pay attention to parameter [Zombies.AttackAnimalsCustom](Description#zombiesattackanimalscustom).
    * [Zombies.AttackAnimals*](Description#zombiesattackanimalshandlerisactive)
* Configuring the relationship between zombies/animals and NPCs (including AI-controlled bots).
    * [Zombies.FriendlyNPC](Description#zombiesfriendlynpc)
* Settings for zombie attacks on vehicles, vehicle damage, attacks on players inside vehicles, vehicle durability, as well as damage from collisions with vehicles. Also, if you're interested, you can read [здесь](FAQ#how-does-the-logic-of-vehicle-attack-work) about how the logic of attacking vehicles works.
    * [Zombies.AttackCar*](Description#zombiesattackcarhandlerisactive)
* In the _Vehicles.*_ section, there is an option to influence the noise emitted by the vehicle, flexibly adjust the radius of attracting zombies by the noise of various vehicles. Also, in the _Vehicles.*_ section, you can influence the sound emitted by the vehicle when colliding with infected and the vehicle slowdown when colliding with infected.
    * [Vehicles.Noise](Description#vehiclesnoise)
    * [Vehicles.CollisionsSoundThreshold](Description#vehiclescollisionssoundthreshold)
    * [Vehicles.CollisionsSpeedReductionMultiplier](Description#vehiclescollisionsspeedreductionmultiplier)
* Infected can react to various irritants, such as light and noise items, player noise, door noise, the noise of another infected's body falling, and the screaming of another infected. Their reaction to such irritants, as well as their ability to destroy light and noise items, is customized by the _Zombies.React*_ parameters.
    * [Zombies.React*](Description#zombiesreacthandlerisactive)
    * [Zombies.ReactAndDestroy*](Description#zombiesreactanddestroyflashlightsvisual)
* There is also an option to configure custom irritants, such as mod items that can be turned on and off.
    * [Zombies.CustomIrritants](Description#zombiescustomirritants)
    * [Zombies.ReactCustomIrritants](Description#zombiesreactcustomirritants)
* You can also influence the time after which an infected will lose interest in the irritant if it cannot reach it. This is a global parameter and cannot be configured for a specific type of zombie.
    * [LossInterestToIrritantAfterSeconds](Description#lossinteresttoirritantafterseconds)
* Since infected in the game can hear the sound of doors opening/closing, there is a mechanic for silently opening/closing doors in the game. If you disable the mechanic of quiet door opening/closing for players, zombies will also stop hearing the sound of door opening/closing. By default, the quiet door opening function is disabled in the modification, and only the quiet door closing function is active. However, if for any reason you wish to enable the quiet door opening function, please make sure to read [this FAQ item](FAQ#Двери-карты-ключей-могут-быть-открыты-с-использованием-функции-тихого-открытия-двери-и-также-могут-быть-выломаны-зараженными-как-это-исправить).
    * [Players.QuietDoorOpeningMechanic*](Description#playersquietdooropeningmechanicisactive)
* You can enable or disable the ability to butcher zombies like animals, and also configure the list of items that will drop from them.
    * [Zombies.CanBeButchered](Description#zombiescanbebutchered)
    * [Zombies.Butchering*](Description#zombiesbutcheringseconds)
    * [Zombies.ItemsAfterButchering](Description#zombiesitemsafterbutchering)
* When taking damage from zombies, the player's camera shakes, but this can be disabled.
    * [Zombies.CameraShakeToPlayerIntensity](Description#zombiescamerashaketoplayerintensity)
* There is also the option to configure the knockback of zombies when they receive damage (shock).
    * [Zombies.DamageToZombieShockToStun*](Description#zombiesdamagetozombieshocktostunhandlerisactive)
* There is a possibility to flexibly adjust the damage of various weapons against different types of zombies. These settings only affect damage to zombies.
    * [Zombies.DamageToZombieWeaponsMultipliers](Description#zombiesdamagetozombieweaponsmultipliers)
* There is an option to configure the resistance of zombies to chemical zones.
    * [Zombies.ResistContaminatedEffect](Description#zombiesresistcontaminatedeffect)
* You can disable players ability to cripple infected legs, as well as configure the spawn of zombies with crippled legs.
    * [Zombies.AllowCrawling](Description#zombiesallowcrawling)
    * [Zombies.RespawnInCrawlingChancePercent](Description#zombiesrespawnincrawlingchancepercent)
* You can disable or enable searching of zombies/players bodies by players, as well as adjust the search time, or forbid searching if the player is holding something in their hands. You can also enable/disable debuffs if a player searches a body without gloves or a mask.
    * [Zombies.SearchBody*](Description#zombiessearchbodytoviewcargo)
    * [Players.SearchBodyToViewCargo](Description#playerssearchbodytoviewcargo)
* If necessary, you can disable the ability for a player to perform a backstab on an infected.
    * [Zombies.CanBeBackstabbed*](Description#zombiescanbebackstabbedhandlerisactive)
* The following parameters can affect the vanilla visibility multiplier of a player by infected, for any time of day.
    * [Zombies.VisionRangeMultiplier*](Description#zombiesvisionrangemultiplierday)
* If necessary, you can configure the size of infected, which will be randomly generated within the specified parameters from and to. By default, this option is disabled.
    * [Zombies.Size*](Description#zombiessizehandlerisactive)
* There is an option to influence the multiplier of the vanilla noise level emitted by the player. In general, if you are interested in making infected less sensitive to player sounds, you need to study [this FAQ item](FAQ#how-to-make-zombies-less-sensitive-to-player-noise), as several mechanics are responsible for this.
    * [Players.NoiseMultiplier*](Description#playersnoisemultiplierday)
* There is an option to make any clothing camouflage, affecting its visibility multipliers. It is possible to set the multiplier to "0", and infected will not see the player at all.
    * [Players.CamoClothingVisibilityMultipliers](Description#playerscamoclothingvisibilitymultipliers)
* Settings for the search sphere and extended search mode. Typically, this is not required, as the functionality has been thoroughly tested and is currently well-balanced and functioning as intended. You can learn about what search spheres are by watching [this video](https://youtu.be/bjz2MtyO4Co?t=268) (enable subtitles).
    * [Zombies.SearchSphere*](Description#zombiessearchhandlerisactive)
* This modification uses its own custom damage distribution system for limbs. For example, infected in this modification can attack the player's head, but if the player is blocking, the damage is redirected to the arms. If for any reason you don't like this mechanic, if you don't like that infected deal damage to the head and damage headgear, and you want to revert to the vanilla system, you can do so using this parameter.
    * [Players.OverrideGetHitComponentChances](Description#playersoverridegethitcomponentchances)
* In this modification, pathfinding for infected is enabled by default both on water and underwater. This is done through the game config (config.cpp) and cannot be disabled through the configuration of this modification. However, you can disable their ability to walk on water, for this, please refer to [this FAQ item](FAQ#infected-walk-in-water-and-underwater-how-can-this-be-fixed).
