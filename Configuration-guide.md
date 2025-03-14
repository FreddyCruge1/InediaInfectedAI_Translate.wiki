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
* Настройки для защиты от повреждений при падении с высоты.
    * [Zombies.FallHandler*](Description#zombiesfallhandlerisactive)
* Инфицированные в ближнем бою стали немного умнее.
Теперь они безрассудно бросаются только на игрока, который отвернулся к ним спиной.
Однако, если игрок смотрит на них прямо, инфицированные анализируют угрозу и могут замедлиться в определенный момент, тем самым уклоняясь от мощного удара.
Это создаст значительные проблемы для тех, кто привык убивать инфицированных точным ударом в голову по мере их приближения, уже рефлекторно ощущая, когда наносить удар.
Теперь бои станут менее предсказуемыми и более интенсивными, так как даже один инфицированный при определенных обстоятельствах может нанести урон независимо от опыта игрока и уровня подготовки в ближнем бою.
Используя следующие параметры, вы можете настроить шанс замедления инфицированных и время восстановления, или отключить эту механику полностью.
    * [Zombies.MeleeAttacksDodge*](Description#zombiesmeleeattacksdodgehandlerisactive)
* В этой модификации есть механика, позволяющая зараженным прыгать на игроков, когда они приближаются к ним, пытаясь оглушить. Это создает дополнительные трудности в борьбе с зараженными, поскольку они получают атаку, которая всегда оглушает игрока, когда они приближаются к зараженному вплотную.
Используя следующие параметры, вы можете настроить вероятность прыжка и время восстановления или вообще отключить эту механику.
    * [Zombies.JumpAttack*](Description#zombiesjumpattackhandlerisactive)
* Настройки различных видов урона (здоровье, шок, выносливость, кровотечение), наносимого зомби игрокам.
    * [Zombies.DamageToPlayer*](Description#zombiesdamagetoplayerhandlerisactive)
* Возможность зараженных атаковать игроков, находящихся в бессознательном состоянии (по умолчанию эта опция включена, что означает, что они будут атаковать игроков, находящихся в бессознательном состоянии).
    * [Zombies.AttackPlayersUnconscious](Description#zombiesattackplayersunconscious)
* При столкновении с зомби игрок может быть оглушен (анимация прерывается, в течение примерно секунды он ничего не может сделать, а также может быть отброшен назад и, возможно, упасть со своего возвышения). Эти параметры можно использовать для настройки шанса или полного отключения этой механики.
    * [Zombies.StunToPlayer*](Description#zombiesstuntoplayerchancepercent)
* Если вам нужно, чтобы оружие было выбито из рук игрока с определенной вероятностью, когда они получают урон от существа, используйте эти параметры. По умолчанию эти шансы устанавливаются на 0%, то есть существа не выбивают оружие из рук персонажа. Не путайте эти параметры с параметрами [Zombies.paintoplayerarms*Disarmmultiplier] (Описание#Zombiespaintoplayerarmsdisarmmultiplier), что зависит от системы боли в Инедии и работает только тогда, когда руки повреждены.
    * [Zombies.DisarmToPlayer*ChancePercent](Description#zombiesdisarmtoplayerchancepercent)
* При получении ущерба от инфицированных или животных - с определенной вероятностью и в определенных условиях игроки могут приобрести агентов различных заболеваний. Используя эти параметры, вы можете настроить, какие агенты передаются, количество передаваемых агентов, вероятность передачи и многое другое. Или вы можете полностью отключить этот механик, установив параметр _zombies.diseaseStoplayerHandlerIsactive_ на «0». Для получения дополнительной информации обратитесь к описаниям параметров.
    * [Zombies.DiseasesToPlayerHandlerIsActive](Description#zombiesdiseasestoplayerhandlerisactive)
    * [Zombies.DiseasesToPlayerAgents](Description#zombiesdiseasestoplayeragents)
* У персонажей есть механик боли. То есть при получении ущерба для конечностей они получат различные дебаффы в зависимости от конечности и степени его ущерба. Это дебюфы, такие как снижение скорости движения, снижение скорости атаки, истощение выносливости и разоружение предметов от рук игрока, в зависимости от типа поврежденной конечности. Эти дебюфы также активировались от повреждения игроков и животных, он включен по умолчанию, и если вы не удовлетворены этим, это может быть индивидуально отключено для игроков, зомби или обоих. Этот мод также вводит систему переломов, глубоких ран и огнестрельных повреждений для каждой конечности, а также внутреннего кровотечения. Если вы хотите полностью отключить систему боли, установите параметр _players.painsystemisactive_ на «0». Если по какой -либо причине вы хотите отключить другие системы, вы можете установить _players.limbsbreaksystemisactive_, _players.limbsdeepwoundsystemisactive_, _players.limbsbulletsystemisactive_, или _players.internalleedingSystemisactive_ to "0". Кроме того, вы можете отключить эти системы для отдельных частей тела отдельно. Также возможно отрегулировать вероятность переломов и глубоких ранов для каждого типа существа индивидуально, используя параметры _zombies.paintoplayerlimbsbreakchancesmultiplier_ и _zombies.paintoplayerlimbsdeepwoundchancesmultiplier_. Кроме того, если вам интересно, вы можете прочитать больше о самой боли [здесь](Inedia-Pain-system-guide). Вы также можете прочитать о медицинской системе, влияющей на боль и травмы, введенные этим модом [здесь](Inedia-Medicine-guide).
    * [Zombies.PainToPlayer*](Description#zombiespaintoplayerhandlerisactive)
    * [Zombies.PainToPlayerLimbsBreakChancesMultiplier](Description#zombiespaintoplayerlimbsbreakchancesmultiplier)
    * [Zombies.PainToPlayerLimbsDeepWoundChancesMultiplier](Description#zombiespaintoplayerlimbsdeepwoundchancesmultiplier)
    * [Players.PainSystemIsActive](Description#playerspainsystemisactive)
    * [Players.LimbsBreakSystemIsActive](Description#playerslimbsbreaksystemisactive)
    * [Players.LimbsDeepWoundSystemIsActive](Description#playerslimbsdeepwoundsystemisactive)
    * [Players.LimbsBulletSystemIsActive](Description#playerslimbsbulletsystemisactive)
    * [Players.InternalBleedingSystemIsActive](Description#playersinternalbleedingsystemisactive)
* Настройки для прыжков зараженного вверх и вниз (вы можете настроить максимальную высоту прыжка, частота прыжков и шанс прыжка).
Кроме того, обратите внимание, что есть параметр _zombies.stuckjumphandlerisactive_, который позволяет зараженным прыгать к игроку, пытаясь сбежать из застрявшей позиции. Этот параметр не зависит от обработчиков прыжков вверх и вниз и должен быть отключен отдельно.
    * [Zombies.UpJump*](Description#zombiesupjumphandlerisactive)
    * [Zombies.DownJump*](Description#zombiesdownjumphandlerisactive)
    * [Zombies.StuckJumpHandlerIsActive](Description#zombiesstuckjumphandlerisactive)
* В этой модификации зараженные имеют возможность бросать снаряды в игроков. Точно так же игроки могут бросить снаряды на зараженных и животных. Ниже приведены настройки, связанные с этой механикой. Вы также можете ссылаться на [раздел FAQ] (FAQ#с приверженностью, чтобы настройка этого механика.
    * [Zombies.ThrowingProjectiles](Description#zombiesthrowingprojectiles)
    * [Zombies.ThrowingProjectilesHandler*](Description#zombiesthrowingprojectileshandlerisactive)
* Если по какой -то причине вы не удовлетворены механикой броска снаряда или механикой прыжков, эта модификация предлагает другого механика, который не позволяет игрокам убивать зараженные, сидя на препятствиях без последствий. Это механик атак дальних атак, в результате которого зараженные будут протянуть руку, чтобы атаковать игрока примерно на том же расстоянии, на котором игрок достигает их. По умолчанию он отключен, но вы можете включить его, отрегулировать радиус, высота препятствия или оставить параметры при их значениях по умолчанию.
    * [Zombies.RangeAttacksHandler*](Description#zombiesrangeattackshandlerisactive)
* С этими параметрами вы можете скорректировать, как зомби привлекают крики других зомби.
    * [Zombies.Scream*](Description#zombiesscreamhandlerisactive)
* Регулировка скорости движения зомби в разных режимах.
    * [Zombies.Speed*](Description#zombiesspeedhandlerisactive)
* Настройки для зараженного восприятия запаха, а также других механиков, связанных с запахами.
    * [Zombies.Smells*](Description#zombiessmellshandlerisactive)
* Способность зараженных атаковать животных. Если на вашем сервере есть пользовательские животные, и вы хотите гибко настроить их дружбу с зараженным, обратите внимание на параметр [Zombies.AttackAnimalsCustom](Description#zombiesattackanimalscustom).
    * [Zombies.AttackAnimals*](Description#zombiesattackanimalshandlerisactive)
* Настройка взаимосвязи между зомби/животными и NPC (включая ботов, контролируемые AI).
    * [Zombies.FriendlyNPC](Description#zombiesfriendlynpc)
* Настройки атаки зомби на транспортные средства, повреждение транспортных средств, атаки на игроков внутри транспортных средств, долговечность транспортных средств, а также повреждение столкновений с транспортными средствами. Кроме того, если вам интересно, вы можете прочитать [здесь](FAQ#how-does-the-logic-of-vehicle-attack-work) о том, как работает логика атакующих транспортных средств.
    * [Zombies.AttackCar*](Description#zombiesattackcarhandlerisactive)
* В разделе _Vehicles.*_ есть возможность влиять на шум, издаваемый транспортным средством, гибко регулировать радиус привлечения зомби шумом различных транспортных средств. Кроме того, в разделе  _Vehicles.*_ вы можете влиять на звук, издаваемый автомобилем при столкновении с зараженными, и на замедление движения автомобиля при столкновении с зараженными.
    * [Vehicles.Noise](Description#vehiclesnoise)
    * [Vehicles.CollisionsSoundThreshold](Description#vehiclescollisionssoundthreshold)
    * [Vehicles.CollisionsSpeedReductionMultiplier](Description#vehiclescollisionsspeedreductionmultiplier)
* Инфицированные могут реагировать на различные раздражители, такие как свет и шум, шум игрока, шум дверей, шум падения тела другого инфицированного и крики другого зараженного. Их реакция на такие раздражители, а также их способность уничтожать световые и шумовые элементы настроены параметрами _Zombies.React*_.
    * [Zombies.React*](Description#zombiesreacthandlerisactive)
    * [Zombies.ReactAndDestroy*](Description#zombiesreactanddestroyflashlightsvisual)
* Существует также возможность настроить пользовательские раздражители, такие как элементы мод, которые можно включать и выключать.
    * [Zombies.CustomIrritants](Description#zombiescustomirritants)
    * [Zombies.ReactCustomIrritants](Description#zombiesreactcustomirritants)
* Вы также можете повлиять на время, в течение которого инфицированные из них потеряют интерес к раздражению, если оно не сможет достичь его. Это глобальный параметр, который не может быть настроен для определенного типа зомби.
    * [LossInterestToIrritantAfterSeconds](Description#lossinteresttoirritantafterseconds)
* Поскольку зараженный в игре может услышать звук открытия/закрытия дверей, в игре есть механик для тихого открытия/закрытия дверей. Если вы отключите механик тихого открытия/закрытия дверей для игроков, Zombies также перестанут слышать звук открытия/закрытия двери. По умолчанию функция тихого открытия двери отключена в модификации, и активна только тихая функция закрытия двери. Однако, если по какой -либо причине вы хотите включить функцию тихого открытия двери, не забудьте прочитать [this FAQ item](FAQ#Двери-карты-ключей-могут-быть-открыты-с-использованием-функции-тихого-открытия-двери-и-также-могут-быть-выломаны-зараженными-как-это-исправить).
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
