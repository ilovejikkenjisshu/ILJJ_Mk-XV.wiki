### 品質目標

そこそこ

### ルール

* 基本的なルールは普通のすごろくと同じ。
* 複数プレイヤーがプレイ中に他のプレイヤーを見つけてタッグを組み、二人同時に死亡することでゴールとなる。
* プレイヤーはステージの全体の形はわかるが、それ以外の情報（マスの効果やプレイヤーの存在）は近くのものしかわからない。
* プレイヤーはステージ上で移動する方向は自由に決めることができるが、移動能力はダイスに依存する。タッグを組んでいる場合に別々の方向に動こうとした場合、ダイスによるバトルが行われ、勝った方の方向に進む。バトルの結果はタッグの関係性に影響を与える。
* 上記以外のあらゆる決断においてダイスがその結果を左右する。
* プレイヤーの性格パラメータはプレイ開始時にランダムに決定する。
* タッグの片方のみが死亡した場合、タッグは解消され、死者のプレイヤーは全く当たらしいパラメータを持った別人として再スタートする。

### 対象者

物好き

### 物, 振る舞い

* StageManager GameManagerを呼び出す
* GameManager　プレイヤーとマスを呼び出す
* LoadSceneButton シーンを呼び出す
* Player　名前、位置、ステータス、移動、その他のアクション（他プレイヤーとの接触など）
* Square　進行可能なマス

### データ構造

```
public class SimpleStageManager : MonoBehaviour, Stage
{
    Player[] Stage.GetPlayers();
    Square[] Stage.GetSquares();
    void Start();
    void Update();
}
```
```
public class GameManager
    private Player[] players;
    private Square[] squares;

    public GameManager(Stage stage);
}
```
```
public interface Stage
{
    Player[] GetPlayers();
    Square[] GetSquares();
}
```
```
public class Player : MonoBehaviour
{
    public string GetName();
    void Start();
    void Update();
}
```
```
public class NormalSquare : Square
{
    public List<Square> nextSquares;

    public override List<Square> GetNext();
    protected override void Start();
    void Update();
}
```
```
public abstract class Square : MonoBehaviour
{
    public GameObject guideArrow;

    public abstract List<Square> GetNext();
    private void GenerateGuideArrow();
    protected virtual void Start();
}
```
```
public class LoadSceneButton : MonoBehaviour
{
    public string SceneName;

    public void LoadTargetScene();
}
```

### 関数(クラス)の仕様

#### SimpleStageManager
  * Player[] Stage.GetPlayers()
    * プレイヤーを呼び出す
  * Square[] Stage.GetSquares()
    * マスを呼び出す
  * void Start()
    * 初期化処理　GameMmanagerを呼び出す
  * void Update()
    * 毎フレーム行う処理

#### GameMmanager
  * GameManager(Stage stage)
    * プレイヤーとマスを呼び出す

#### Player
  * string GetName()
    * プレイヤー名を返す
  * void Start()
    * 初期化処理
  * void Update()
    * 毎フレーム行う処理

#### NormalSquare
  * List<Square> GetNext()
    * 進行可能なマスを返す
  * void Start()
    * 初期化処理
  * void Update()
    * 毎フレーム行う処理

#### Square
  * void GenerateGuideArrow()
    * 進行可能なマスを矢印で繋ぐ
  * void Start()
    * 初期化処理

#### LoadSceneButton
  * LoadTargetScene()
    * シーンを呼び出す

### テスト計画

* マップ（マス、プレイヤー）の表示
* マスが正しく繋がっている
* プレイヤーの動作
* マスの処理
* ゴール判定

### 分担

タスクを細かく切り分けて、やれそうなやつを自分で勝手に取っていく
