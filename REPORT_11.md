# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724210
## ServerとClientの分担図
TODOの情報を表示するTodoListとTodoItemをServer Componentとし、ボタンのクリックを行うToggleButtonと、文字の入力を扱うAddTodoFormをClient Componentとした。

TODOの情報の表示、追加、ボタンのクリックができた。

 <ToggleButton id={todo.id} completed={todo.completed} />

 export function TodoList({ todos }: TodoListProps) {
    return (   
        <ul>
            {todos.map((todo: Todo) => (
                <TodoItem key={todo.id} todo={todo} />
            ))}
        </ul>
    );
}

"use client";
import { useState } from "react";
export function AddTodoForm() {
    const [title, setTitle] = useState<string>("");
    return (
        <section>
            <label>新しいTODO
                <input value={title} onChange={(event) => setTitle(event.target.value)} />
            </label>
            <p>入力中：{title}</p>
            <p>今回は入力の確認まで。</p>
        </section>
    );
}
## Propsの型と境界を置いた理由
TODOのIDは数値であるためnumber型、完了状態は真偽値であるためboolean型とした。また、クリック操作が必要なToggleButtonにのみ"use client"を記述し、表示を担当するServerと操作を担当するClientの境界を設けた。

completedがtrueの場合とfalseの場合で完了、未完了が表示さた。また、ボタンをクリックすると、対応するTODOのIDがブラウザのConsoleに出力された。

"use client";
type ToggleButtonProps = {
    id: number;
    completed: boolean;
};

export function ToggleButton({ id, completed }: ToggleButtonProps) 

<ToggleButton id={todo.id} completed={todo.completed} />
## 入力とクリックの確認
AddTodoFormではuseStateとonChangeを用いて入力内容を管理し、画面に反映させた。また、ToggleButtonではonClickを用いて、クリックされたTODOのIDをConsoleに出力するようにした。

入力欄に文字を入力すると、入力内容がリアルタイムで画面に反映されることを確認した。また、ボタンをクリックすると、完了、未完了が切り替わり、対応するTODOのIDがConsoleに表示されることを確認した。

const [title, setTitle] = useState<string>("");
<input value={title}
    onChange={(event) => setTitle(event.target.value)} />
<p>入力中：{title}</p>

<button onClick={() => console.log(id)}>
    {label}
</button>