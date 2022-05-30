やりたいこと

### Randomオプションにおけるレーンの表示

模倣元のサービスで扱える機能,ランダムで得られたレーンがどの配置かわかるようにする.

以下弄る場所のメモ.

- LaneShuffleModifier

randomから配置出力する関数を用意.

- BMSPlayer

PatternModifierをforEachで回してmodifyしてるところで↑で作った関数を利用しprivateな変数へ置く.

またイニシャライズの機構を作る.7key以外にも5key,10key,24keyなど複数パターンがあるためswitchで分岐.

- StringPropertyFactory

Skinからのアクセサ,`randomlane1p` `randomlane2p`を用意してBMSPlayerのrandomlaneを拝借.


### OpenなIRの開発

メインリポジトリ以外の改造版でも使えるようなIRの仕組みを作る. 当ブランチでは実施しない. 

