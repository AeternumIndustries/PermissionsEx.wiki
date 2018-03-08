groups:
  default:
    permissions:
    - - '*'
    worlds:
      Hub:
        permissions:
        - bungeecord.command.server
        - bungeecord.command.list
        - skinsrestorer.playercmds.menu
        - skinsrestorer.playercmds
        - dailyspin.open
        - dailyspin.help
        - blockball.user
        - changeskin.command.skinupdate
        - changeskin.command.setskin
        - changeskin.skin.whitelist.*
        - BungeePortals.portal.*
        - mwm.balance
        - mwm.pay
        - multiverse.help
        - multiverse.core.list.who
        - multiverse.core.list.worlds
        - multiverse.core.info
        - multiverse.core.coord
        - multiverse.core.confirm
        - BannerMaker.use
        - BannerMaker.getBanner
        - BannerMaker.getBanner.free
        - Pet.wolf
        - Pet.bat
        - Pet.spider
        - Pet.PetToHat
        - Pet.PetToMount
        - Pet.summon
        - Pet.help
        - headpets.command
        - headpets.name
        - headpets.ride
        - headpets.mobs.*
        - headpets.pokemon.*
        - headpets.characters.*
        - headpets.christmas.*
        - headpets.alphabet.*
        - headpets.size.*
        - safetrade.request
        - safetrade.accept
        - safetrade.deny
        - duels.duel
        - duels.stats
        - duels.spectate
        - duels.toggle
        - essentials.spawn
        - coordsdesplay.self
        - locate.all
        - lottery.buy
        - lottery.check
        - obr.online
        - essentials.afk
        - essentials.balance
        - essentials.balancetop
        - essentials.chat.color
        - essentials.chat.shout
        - essentials.chat.question
        - essentials.compass
        - essentials.depth
        - essentials.ignore
        - essentials.mail
        - essentials.mail.send
        - essentials.me
        - essentials.msg
        - essentials.pay
        - essentials.ping
        - essentials.signs.use.*
        - essentials.suicide
        - essentials.time
        - essentials.tpa
        - essentials.tpaccept
        - essentials.tpahere
        - essentials.tpdeny
    options:
      rank: '1000'
      prefix: '&7[Player]&f'
      default: true
  vip:
    inheritance:
    - default
    permissions:
    - - '*'
    worlds:
      Hub:
        permissions:
        - xpmultiplier.x10
        - essentials.eco.loan
        - essentials.sethome.multiple
        - essentials.sethome.multiple.vip
        - Pet.snowman
        - Pet.rabbit
        - Pet.cow
        - Pet.pig
        - Pet.blaze
        - Pet.pigman
        - Pet.mooshroom
        - Pet.chicken
        - Pet.irongolem
        - Pet.sheep
        - Pet.villager
        - Pet.zombie
        - Pet.enderman
        - Pet.skeleton
        - Pet.wither
        - Pet.creeper
        - Pet.horse
        - Pet.ocelot
        - Pet.squid
        - Pet.endermite
        - Pet.giant
        - Pet.ghast
        - Pet.witch
        - griefprevention.siegeimmune
    options:
      rank: '900'
      prefix: '&6[VIP]&f'
  Builder:
    inheritance:
    - vip
    permissions:
    - - '*'
    worlds:
      Hub:
        permissions:
        - essentials.protect.pvp
        - worldedit.*
    options:
      rank: '800'
      prefix: '&6[Builder]&f'
  Mod:
    inheritance:
    - Builder
    permissions:
    - - '*'
    worlds:
      Hub:
        permissions:
        - dailyspin.reload
        - safetrade.reload
        - eggcatcher.catch.blaze
        - eggcatcher.catch.cavespider
        - eggcatcher.catch.creeper
        - eggcatcher.catch.elderguardian
        - eggcatcher.catch.enderman
        - eggcatcher.catch.endermite
        - eggcatcher.catch.evoker
        - eggcatcher.catch.ghast
        - eggcatcher.catch.guardian
        - eggcatcher.catch.husk
        - eggcatcher.catch.magmacube
        - eggcatcher.catch.pigzombie
        - eggcatcher.catch.shulker
        - eggcatcher.catch.silverfish
        - eggcatcher.catch.skeleton
        - eggcatcher.catch.skeletonhorse
        - eggcatcher.catch.slime
        - eggcatcher.catch.stray
        - eggcatcher.catch.vex
        - eggcatcher.catch.villager
        - eggcatcher.catch.vindicator
        - eggcatcher.catch.witch
        - eggcatcher.catch.witherskeleton
        - eggcatcher.catch.zombie
        - eggcatcher.catch.zombievillager
        - essentials.protect.pvp
        - essentials.ban
        - essentials.ban.notify
        - essentials.banip
        - essentials.broadcast
        - essentials.clearinventory
        - essentials.delwarp
        - essentials.eco.loan
        - essentials.ext
        - essentials.getpos
        - essentials.helpop.recieve
        - essentials.home.others
        - essentials.invsee
        - essentials.jails
        - essentials.jump
        - essentials.kick
        - essentials.kick.notify
        - essentials.kill
        - essentials.mute
        - essentials.nick.others
        - essentials.realname
        - essentials.setwarp
        - essentials.signs.create.*
        - essentials.signs.break.*
        - essentials.spawner
        - essentials.thunder
        - essentials.time
        - essentials.time.set
        - essentials.protect.alerts
        - essentials.protect.admin
        - essentials.protect.ownerinfo
        - essentials.ptime
        - essentials.ptime.others
        - essentials.togglejail
        - essentials.top
        - essentials.tp
        - essentials.tphere
        - essentials.tppos
        - essentials.tptoggle
        - essentials.unban
        - essentials.unbanip
        - essentials.weather
        - essentials.whois
        - essentials.world
        - essentials.worlds.*
        - permissions.user.promote.default
        - permissions.user.demote.default
        - permissions.manage.membership
    options:
      rank: '700'
      prefix: '&e[Mod]&f'
  Admin:
    inheritance:
    - Mod
    worlds:
      Hub:
        permissions:
        - mv.bypass.gamemode.world
        - mv.bypass.gamemode.askyblock
        - essentials.*
        - multiverse.*
        - essentials.protect.pvp
        - '*'
    options:
      rank: '100'
      prefix: '&6[Admin]&f'
      suffix: '&4'
schema-version: 1