Unit.tsに`class Unit`が定義されています。

ユーザはこのUnitを継承してキャラクター等を定義します。

# メンバ変数
## isAlive: boolean = true;
このUnitが有効かどうか示す。falseにであった場合、次のsceneのUpdate()の呼ばれたときにsceneから除外される。
## priority: number = 0;
Update()の呼ばれる優先度。未実装。
## core: Core = null;
ゲームエンジンのコアへの参照。
## scene: Scene = null;
所属するシーンへの参照。
## frame: number = 0;
Update()の呼ばれた回数。
## allObject3D: THREE.Object3D[] = [];
このUnitに紐づけられているすべての立体オブジェクト。
## objects: THREE.Object3D[] = [];
このUnitに紐づけられているすべての立体オブジェクト。ただし物理オブジェクトの描画用のオブジェクトを除く。
## sprites: Array<THREE.Object3D | TiledTexturedSprite> = [];
このUnitに紐づけられているすべてのスプライト。
## physicObjects: PhysicObject[] = [];
このUnitに紐づけられているすべての物理オブジェクト。
## raycastTarget: boolean = false;
このUnitがSceneのRaycast関数のターゲットになるか。
## onRaycastedCallback: (intersections: THREE.Intersection[], message: object) => void = null;
SceneのRaycast関数でキャストされた際に呼ばれるコールバック。
messageを用いてSceneからメッセージを受け取る。

# メンバ関数
WIP
