![Frame data](images/banner-Frame-Data.svg)

Ember's own frame data for every fighter, read from the game's files and run through Ember's battle simulator, then checked in the game. Pick a fighter:

[Abel](Frame-Data-Abel) · [Adon](Frame-Data-Adon) · [Akuma](Frame-Data-Akuma) · [Balrog](Frame-Data-Balrog) · [Blanka](Frame-Data-Blanka) · [C. Viper](Frame-Data-C-Viper) · [Cammy](Frame-Data-Cammy) · [Chun-Li](Frame-Data-Chun-Li) · [Cody](Frame-Data-Cody) · [Dan](Frame-Data-Dan) · [Decapre](Frame-Data-Decapre) · [Dee Jay](Frame-Data-Dee-Jay) · [Dhalsim](Frame-Data-Dhalsim) · [Dudley](Frame-Data-Dudley) · [E. Honda](Frame-Data-E-Honda) · [El Fuerte](Frame-Data-El-Fuerte) · [Elena](Frame-Data-Elena) · [Evil Ryu](Frame-Data-Evil-Ryu) · [Fei Long](Frame-Data-Fei-Long) · [Gen](Frame-Data-Gen) · [Gouken](Frame-Data-Gouken) · [Guile](Frame-Data-Guile) · [Guy](Frame-Data-Guy) · [Hakan](Frame-Data-Hakan) · [Hugo](Frame-Data-Hugo) · [Ibuki](Frame-Data-Ibuki) · [Juri](Frame-Data-Juri) · [Ken](Frame-Data-Ken) · [M. Bison](Frame-Data-M-Bison) · [Makoto](Frame-Data-Makoto) · [Oni](Frame-Data-Oni) · [Poison](Frame-Data-Poison) · [Rolento](Frame-Data-Rolento) · [Rose](Frame-Data-Rose) · [Rufus](Frame-Data-Rufus) · [Ryu](Frame-Data-Ryu) · [Sagat](Frame-Data-Sagat) · [Sakura](Frame-Data-Sakura) · [Seth](Frame-Data-Seth) · [T. Hawk](Frame-Data-T-Hawk) · [Vega](Frame-Data-Vega) · [Yang](Frame-Data-Yang) · [Yun](Frame-Data-Yun) · [Zangief](Frame-Data-Zangief)

## Reading the tables

- **Startup**: frames until the move can hit, counting the hit frame itself.
- **Active**: frames the move can hit; `2(1)3` = 2 frames, a 1-frame gap, 3 frames; `2(6)×4 2` = 2 frames and a 6-frame gap four times, then 2 frames.
- **Recovery**: frames after the last active frame until you can act.
- **On hit / On block**: your frames ahead (+) or behind (-) once both of you can act.
- **°**: the number was also measured in the game. **KD**: knocks down.
- **Notes**: short tags such as Proj, Inv (invincible frames) or Whiffs cr. (misses crouching); each page has a Key that explains them.
- **Total, Hitstun, Blockstun** sit at the right end of each table.
