Türkçe (Turkish) - Special thanks for ([krofex](https://discord.com/users/419886959322726420)) ❤️ 


config.yml
```
#
#    Author by @Weesli
#

options:
  prefix: '&6Claim &8>> '
  # System showing the claim zone for players
  # 'Particle' and 'Border' are available.
  viewer-mode: particle
  # Storage type can be 'YAML' or 'MySQL'
  storage-type: YAML
  # Economy type can be 'VAULT' or 'none' or 'PLAYER_POINTS'
  economy-type: VAULT
  # sended location to all player when Exploded claim from any causes
  # if you don't want this setting, you change enabled to false
  claim-timeout-message:
    enabled: true
    text:
    - '&b%player% &aisimli oyuncunun bu kordinattaki &b%x% &b%z% claimi yok edildi!'
  # Worlds where Claim receipt is open
  active-worlds:
  - world
  enter-message:
    enabled: true
    # The format of the text that will appear when the player enters the region.
    # The format types are 'actionbar', 'title' and 'bossbar'.
    # To add a subtitle for title, you can add <> between two sentences. example. You have entered the territory of %player% <> Be careful
    format: bossbar
    text: '&cClaim Sahibi &f%player%'
  time-format: '%week%w %day%d %hour%h %minute%m %second%s'
  # If you set the storage-type to 'MySQL' it will automatically use this one!
  database:
    host: localhost
    port: 3306
    username: root
    password: ''
    database: rclaims
  # Hologram usage (Optional)
  hologram:
    enabled: false
    # RClaim offers 1 options for holograms and which one you choose is entirely up to you.
    # Options = 'DecentHologram'
    # Only the person with the claim can see it
    hologram-module: DecentHologram
    hologram-settings:
      hologram-lines:
      - '&eClaim Sahibi'
      - '&8'
      - '&aSahip : &f%player%'
      - '&a'
      - '&eKalan SÃ¼re : %rclaim_<id>_time%'

claim-settings:
  # if change this setting of 0, claim is be free
  claim-cost: 10000
  # claim duration in days
  claim-duration: 30
  default-claim-status:
    SPAWN_ANIMAL: true
    SPAWN_MONSTER: false
    EXPLOSION: false
    PVP: false
```

menus.yml

```
#
#           Author by @Weesli
#

main-menu:
  title: '&8Claim Yönetimi'
  size: 27
  children:
    claims:
      title: '&eSenin Claimlerin'
      material: GRASS_BLOCK
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claimlerini Görüntüleyebilirsin!'
      slot: 4
    upgrade-claim:
      title: '&eClaimini Yükselt'
      material: BEACON
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claimini yükselt!'
      slot: 10
    members:
      title: '&eÜyeleri Yönet'
      material: PLAYER_HEAD
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak üyeleri yönetebilirsin!'
      slot: 13
    options:
      title: '&eClaim Ayarları'
      material: REDSTONE_BLOCK
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claiminin ayarlarına girebilirsiniz!'
      slot: 16
claims-menu:
  title: '&8Senin Claimlerin'
  size: 54
  item-settings:
    title: '&eElinde bulunan claim miktarın #<count>'
    material: GRASS_BLOCK
    custom-model-data: 0
    lore:
    - '&8'
    - '&aX: <x>'
    - '&aZ: <z>'
    - '&aKalan Süre: <time>'
    - '&a'
    - '&aTıklayarak claimini yükseltebilirsin!'
    - '&aShift ve SağTıklayarak claimi silebilirsin'

upgrade-menu:
  title: '&8Claiminin süresini yükselt'
  size: 9
  item-settings:
    title: '&eSüreyi Yükselt'
    material: BEACON
    custom-model-data: 0
    lore:
    - '&8'
    - '&aFiyat : &f<cost>'
    - '&8'
    - '&aTıklayarak Claiminin süresini yükseltebilirsin!'
    slot: 4


members-menu:
  title: '&8Claim Üyeleri'
  size: 54
  add-member:
    title: '&eÜye Ekle'
    material: NAME_TAG
    custom-model-data: 0
    lore:
    - '&8'
    - '&aİsmi girerek üyeyi ekleyebilirsin!'
    slot: 49
  item-settings:
    title: '&eÜye, <name>'
    material: PLAYER_HEAD
    custom-model-data: 0
    lore:
    - '&a'
    - '&aTıklayarak üyeyi yönetebilirsin!'
    - '&aShift ve tıklayarak üyeyi silebilirsin'

options-menu:
  title: '&8Claim Seçenekleri'
  size: 27
  children:
    spawn-animal:
      title: '&eHayvan Canlanması'
      material: SHEEP_SPAWN_EGG
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claiminde hayvan canlandırabilirsin!'
      slot: 10
    spawn-monster:
      title: '&eCanavar canlandırması'
      material: SKELETON_SPAWN_EGG
      custom-model_data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claiminde canavar canlandırabilirsin!'
      slot: 12
    pvp:
      title: '&ePVP''yi aktif edebilirsin'
      material: DIAMOND_SWORD
      custom-model_data: 0
      lore:
      - '&8'
      - '&aTıklayarak Claiminde pvp''yi aktif edebilirsin!'
      slot: 14
    explosion:
      title: '&ePATLAMALARI AKTIF ET'
      material: TNT
      custom-model_data: 0
      lore:
      - '&8'
      - '&aTıklayarak patlamaları aktif edebilirsin!'
      slot: 16

resize-menu:
  title: '&8CLAIMINI BOYUTLANDIR'
  size: 54
  children:
    empty-claim:
      title: '&eBoş Claim'
      material: WHITE_WOOL
      custom-model_data: 0
      lore:
      - '&8'
      - '&eX : &f<x>'
      - '&eZ : &f<z>'
      - '&e'
      - '&eFiyat : &f<cost>'
      - '&e'
      - '&aTıklayarak claimi satın alabilirsin'
    self-claim:
      title: '&eAKTIF CLAIM'
      material: GREEN_WOOL
      custom-model_data: 0
      lore:
      - '&8'
      - '&eX : &f<x>'
      - '&eZ : &f<z>'
      - '&e'
    not-available-claim:
      title: '&eMEVCUT OLMAYAN CLAIM'
      material: RED_WOOL
      custom-model_data: 0
      lore:
      - '&8'
      - '&eX : &f<x>'
      - '&eZ : &f<z>'
    starter-claim:
      title: '&eSENIN CLAIMIN'
      material: BLACK_WOOL
      custom-model_data: 0
      lore:
      - '&8'
      - '&eX : &f<x>'
      - '&eZ : &f<z>'

permissions-menu:
  title: YETKILENDIRME MENUSU
  size: 27
  children:
    block-break:
      title: Blok Kırma
      material: STONE_PICKAXE
      custom-model-data: 0
      lore:
      - Blok kırmayı aktif edebilirsin.
      slot: 1
    block-place:
      title: Blok Yerleştirme
      material: STONE
      custom-model-data: 0
      lore:
      - Blok koymayı aktif edebilirsin.
      slot: 10
    pickup-item:
      title: Eşya Toplama
      material: DIAMOND
      custom-model-data: 0
      lore:
      - Eşya toplamayı aktif edebilirsin.
      slot: 19
    drop-item:
      title: Eşya Bırakma
      material: IRON_INGOT
      custom-model-data: 0
      lore:
      - Eşya bırakmayı aktif edebilirsin.
      slot: 3
    container-open:
      title: Sandık Kullanma
      material: CHEST
      custom-model-data: 0
      lore:
      - Sandık kullanmayı aktif edebilirsin.
      slot: 12
    interact-entity:
      title: Etkileşim
      material: IRON_SWORD
      custom-model-data: 0
      lore:
      - Tıklayarak etkileşimi aktif hale getirebilirsin.
      slot: 21
    attack-animal:
      title: Hayvanlara Saldırma
      material: BOW
      custom-model-data: 0
      lore:
      - Tıklayarak hayvanlara saldırmayı aktif hale getirebilirsin.
      slot: 5
    attack-monster:
      title: Canavarlara Saldırma
      material: DIAMOND_SWORD
      custom-model-data: 0
      lore:
      - Tıklayarak canavarlara saldırmayı aktif hale getirebilirsin.
      slot: 14
    break-container:
      title: Sandık Kırma
      material: BARREL
      custom-model_data: 0
      lore:
      - Tıklayarak kırmayı deaktif hale getirebilirsin.
      slot: 23
    use-door:
      title: Kapı Kullanımı
      material: LEVER
      custom-model_data: 0
      lore:
      - Tıklayarak kapı kullanımını aktif hale getirebilirsin.
      slot: 7
    use-portal:
      title: Portal Kullanımı
      material: OBSIDIAN
      custom-model_data: 0
      lore:
      - Tıklayarak portal kullanımını aktif hale getirebilirsin.
      slot: 16
    use-potion:
      title: Iksir Kullanımı
      material: POTION
      custom-model_data: 0
      lore:
      - Tıklayarak iksir kullanımını aktif hale getirebilirsin.
      slot: 25

verify-menu:
  title: '&8Emin misin?'
  size: 9
  children:
    confirm:
      title: '&eEvet'
      material: GREEN_WOOL
      custom-model-data: 0
      lore:
      - '&8'
      - '&aTıklayarak eylemini onaylayabilirsin!'
      slot: 2
    deny:
      title: '&cHayır'
      material: RED_WOOL
      custom-model_data: 0
      lore:
      - '&8'
      - '&aTıklayarak eylemini reddedebilirsin!'
      slot: 6
```

```
IS_NOT_SUITABLE: '&cBu bölge zaten claimli!'
SUCCESS_CLAIM_CREATED: '&aClaim başarıyla oluşturuldu!'
ENTER_A_PLAYER_NAME: '&cLütfen oyuncu ismi giriniz!'
TARGET_NOT_FOUND: '&cOyuncu bulunamadı!'
TRUSTED_PLAYER: '&aOyuncu claimine eklendi'
UNTRUSTED_PLAYER: '&aOyuncu claimlerinden silindi'
NOT_TRUSTED_PLAYER: '&cBu oyuncu zaten güvenilir listeye eklenmedi!'
ALREADY_TRUSTED_PLAYER: '&cBu oyuncu zaten güvenilir listede!'
PREVIEW_OPENED: '&aClaim gösterimindesin eğer satın almak istersen /claim
  yazarak onaylayabilirsin'
HASNT_MONEY: '&cİsteğin için maalesef yeterli paran yok!'
TIME_UPGRADE: '&aTalep süresi uzatıldı!'
HOME_SET: '&aEv isteğiniz başarıyla gerçekleşti'
HASNT_HOME: '&cEvin maalesef yok!'
YOU_DONT_IN_CLAIM: '&cBunun için claime ihtiyacın var!'
CANNOT_CLAIM_MULTIPLE_CLAIMS: '&c1 claimden daha fazlasını claimleyemezsin'
UNCLAIMED_CLAIM: '&aClaimin silinerek chunk temizlendi'
NOT_YOUR_CLAIM: '&cBurası artık senin claimin değil!'
CONFIRM_UNCLAIMED: '&cEğer claimi silmekten eminsen bunu yazabilirsin /unclaim confirm'
YOU_CANT_PLACE_SPAWNER: '&cSadece senin claiminde spawner yerleştirebilirsin.'
NOT_IN_CLAIMABLE_WORLD: '&cBu dünyada claim sahiplenemezsin!'

# Permission messages
PERMISSION_BLOCK_PLACE: '&cBuraya blok koyamazsın!'
PERMISSION_BLOCK_BREAK: '&cBurada blok kıramazsın!'
PERMISSION_CONTAINER_OPEN: '&cBu fıçıya erişimin yok!'
PERMISSION_PICKUP_ITEM: '&Bu alandan eşya toplayamazsın!'
PERMISSION_DROP_ITEM: '&cBu alanda eşya bırakamazsın!'
PERMISSION_ATTACK_ANIMAL: '&cBu alanda hayvanlara zarar veremezsin'
PERMISSION_ATTACK_MONSTER: '&cBu alanda canavarlara zarar veremezsin'
PERMISSION_ENTITY_INTERACT: '&cBu alanda herhangi bir şeyle etkileşime giremezsin'
PERMISSION_BREAK_CONTAINER: '&cBurada fıçı kıramazsın!'
PERMISSION_DOOR_OPEN: '&cBu alanda kapı açamazsın!'
PERMISSION_ENTER_PORTAL: '&cBu alanda portala giremezsin!'
PERMISSION_USE_POTION: '&cBu alanda iksir kullanamazsın!'

# Status messages
STATUS_PVP: '&cBu alanda PVP kapalıdır!'

# Admin messages

DELETED_CLAIMS: '&c%player% İsimli oyuncunun claimi başarıyla silindi!'
```