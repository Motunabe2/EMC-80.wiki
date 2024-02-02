# Input/Output
どんなに小規模なシステムでも入出力ポートは必要です。例えば普段我々が使用する携帯電話のSIMカードは32bitコンピュータなのですが、これにもシリアルIOがそなわっているんです。<br>
どんなに高性能なCPUを持っていてもIOがなければただの文鎮です。なので、MC-80にもIOをつけることにしました。<br>
それが、i8251（SIO）なのです。このICは特に高性能といったわけではなかったのですが、そこそこ安く機能的にも不足はなかった為いろいろなシステムで使用されました。<br>
今回本コンピュータでも使用するのですが、エミュレータを作る初期の段階ではここで躓くと後が大変になってしまうので、ここは簡単に作っていこうと思います。<br>
<br>
## Debug_COM
ごくごく簡単に作ったものですが、一応ホスト側のCOMポートを使用し、シリアル通信する事ができます。<br>
このクラスはEmulation Engineを開発する前に書いたものなので、多少の修正は必要にはなると思いますが基本的な動作は一緒です。<br>
DEBUG_COM.h
```cpp
class DEBUG_COM :public DEVICE
{
public:
    DEBUG_COM();
public:
    uint8_t Read(uint16_t adr);
    uint8_t Write(uint16_t adr, uint8_t dat);
    uint8_t Update();
    uint8_t reg[4];
private:
    i8251 sio;

};
```

<br>
割り込みを利用したオウム返し
```asm
MAIN:
                    LD      IX,HELLO    ;文字列のアドレスを指定
                    LD      B,10        ;文字列の文字数を指定
SEC:                LD      A,(IX+0)    ;Aレジスタにインデックスレジスタが指すアドレスのデータをロード
                    OUT     0,A         ;Aレジスタのデータを出力バッファにセット
                    INC     IX          ;IXレジスタをインクリメント
                    LD      A,1         ;Aレジスタに設定レジスタのアドレスをセット
                    OUT     1,A         ;設定レジスタへ1を入力

                    DEC     B           ;Bレジスタをデクリメント
                    JP      NZ,SEC      ;ゼロフラグが建ってなかったら
                    HALT                ;きゅうけーい

HELLO               DB      'HELLOWORD' ;出力する文字列

END:
```

```
;割り込みを利用したオウム返し

MAIN:
        EI
        IM      0
LOOP1:  ADD     A
        nop
        JP      LOOP1

        ORG     010H
   
INTRAPT_CALL:
        IN      A,0             ;0番読み込んで
        OUT     0,A             ;受け流す
        LD      A,1             ;１番選択
        OUT     1,A             ;送信
        RETI
        ;JP      LOOP1           ;メインに戻る 
END:
```