## 必要な機能
・選択物をカーソル位置に移動させる  
・カーソルを選択位置に移動させる  

## 概要
Buttonを叩く  
└Buttonのif内→　setcursor()  
　└setcursor()→　get_selectposition()とset_3dcursor()  
　　├get_selectposition()→　今選択しているオブジェクトのpositionを返す   
　　├set_3dcursor()→　vrctor3を受け取ってカーソルの位置を変更する  

Buttonを叩く  
└Buttonのif内→　setselectobjects()  
　└setselectobjects()→　get_3dcursor()とset_selectpositions()  
　　├get_3dcursor()→　3dcursorのpositionオブジェクトの位置を変更する  
　　├set_selectposition()→　Vector3を受け取って、選択中のオブジェクトの位置を変える  

## 想定される状況
・ユーザーは一つのオブジェクトを選択している
・ユーザーは複数のオブジェクトを選択している
・オブジェクトのPivotはCenterである
・オブジェクトのPivotはOriginである
・カーソルのポジションを代入前にいじる（カーソルをグリッドへ、カーソルを原点へ）


## 関数
