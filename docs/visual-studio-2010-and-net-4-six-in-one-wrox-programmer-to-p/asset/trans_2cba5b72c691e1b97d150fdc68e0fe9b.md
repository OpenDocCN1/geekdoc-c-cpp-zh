

## Ast 模块

Ast 模块为你的算术表达式定义了抽象语法树（AST）类型。这些包括以下内容：

- 数字，表示为浮点数
- 二元运算，例如加法或乘法
- 变量，即你将要在要绘制的公式中使用的单个变量
- 函数调用，你将支持其中的一些原始函数，例如正弦和余弦

```
module Ast =

type var = string

type Expr =
    | Number of float
    | BinOp of (float -> float -> float) * Expr * Expr
    | Var of var
    | FunApply of var * Expr

static member Sum (e1, e2) = BinOp ( ( + ), e1, e2)
static member Diff (e1, e2) = BinOp ( ( - ), e1, e2)
static member Prod (e1, e2) = BinOp ( ( * ), e1, e2)
static member Ratio (e1, e2) = BinOp ( ( / ), e1, e2)
```

你为该类型添加的静态成员将使以后创建使用四种基本算术运算符的表达式变得更加容易。

## 语言模块

语言模块包含将字符串解析为你先前定义的 AST 表示的函数。解析器的核心是 matchToken，它接受一个正则表达式模式和一个输入字符串，并返回一对字符串的 Some 值（一个用于匹配部分，一个用于剩余字符串），或 None 值（如果无法匹配正则表达式模式）。

然后使用此函数构建各种部分主动模式，这些模式可以匹配不同类型的标记（终结符）和非终结符。（这些对应于语法产生式，由必须在产生式“归约”之前解析的各种符号组成。）

你从求和构建表达式，求和反过来可以是项的乘积，项反过来可以是各种因子，例如数字、变量或函数调用。

```
module Language =

open System
open System.Text.RegularExpressions

let matchToken pattern s =
    Regex.Match(s, "^" + pattern + " ", RegexOptions.Multiline)
    |> fun m ->
        if m.Success then
            (m.Groups.[1].Value, m.Groups.[2].Value) |> Some
        else
            None

let (|WHITESPACE|_|) = matchToken @"[ \t\n\r]+"

let rec MatchTokensNOWs s pattern =
    match (|WHITESPACE|_|) s with
    | Some (_, rest) ->
        matchToken pattern rest
    | None ->
        matchToken pattern s

let matchToken s f pattern =
    pattern
    |> MatchTokensNOWs s
    |> Option.bind f

let matchSymbol s pattern =
    s |> matchToken s (fun (_, rest) -> rest |> Some)

let rec (|Star|_|) f acc s =
    match f s with
    | Some (res, rest) ->
        (|Star|_|) f (res :: acc) rest
    | None ->
        (List.rev acc, s) |> Some

let (|NUMBER|_|) s =
    @"[0-9]+(\.[0-9]+)?"
    |> MatchToken s
    (fun (n, rest) -> (n |> Double.Parse, rest) |> Some)

let (|ID|_|) s =
    @"[a-zA-Z]+"
    |> MatchToken s (fun res -> res |> Some)

let (|PLUS|_|) s = @"\+" |> MatchSymbol s
let (|MINUS|_|) s = @"-" |> MatchSymbol s
let (|MUL|_|) s = @"\*" |> MatchSymbol s
let (|DIV|_|) s = @"/" |> MatchSymbol s
let (|LPAREN|_|) s = @"(" |> MatchSymbol s
let (|RPAREN|_|) s = @")" |> MatchSymbol s

let rec (|Factor|_|) = function
    | NUMBER (n, rest) ->
        (Ast.Expr.Number n, rest) |> Some
    | ID (v, rest) ->
        match rest with
        | LPAREN (Expression (arg, RPAREN rest)) ->
            {Ast.Expr.FunApply (v, arg), rest} |> Some
        | _ ->
            (Ast.Expr.Var v, rest) |> Some
    | LPAREN (Expression (e, RPAREN rest)) ->
        (e, rest) |> Some
    | _ ->
        None

and (|Term|_) = function
| Factor (e1, rest) ->
    match rest with
    | MUL (Term (e2, rest)) ->
        (Ast.Expr.Prod (e1, e2), rest) |> Some
    | DIV (Term (e2, rest)) ->
        (Ast.Expr.Ratio (e1, e2), rest) |> Some
    | _ ->
        (e1, rest) |> Some
    | _ ->
        None

and (|Sum|_) = function
| Term (e1, rest) ->
    match rest with
    | PLUS (Sum (e2, rest)) ->
        (Ast.Expr.Sum (e1, e2), rest) |> Some
    | MINUS (Sum (e2, rest)) ->
        (Ast.Expr.Diff (e1, e2), rest) |> Some
    | _ ->
        (e1, rest) |> Some
    | _ ->
        None

and (|Expression|_) = (|Sum|_)

let (|Eof|_) s =
    if String.IsNullOrEmpty s then
        Some ()
    else
        match s with
        | WHITESPACE (_, rest) when String.IsNullOrEmpty rest ->
            Some ()
        | _ ->
            None
```

## 求值器模块

此模块实现你的求值器——一个接受 AST 项并根据环境对其进行求值的函数。你将把环境建模为字符串-浮点数对的列表，将浮点数值映射到给定变量。

求值器的工作方式如下：

- 对于数字，它返回该数字。
- 对于二元运算，它对两个操作数求值，并对它们调用二元运算以计算结果。
- 对于变量，它尝试在环境中定位变量，如果成功，则返回其绑定值。否则，它会引发一条包含未找到变量名称的错误消息。
- 对于函数调用，它检查两个内置函数，并用求值后的单个参数调用它们。
- 在其他所有情况下，它都会报告错误。

```
module Evaluator =
    open System
    open Ast

    let rec Eval (env: (string * float) list) e =
        match e with
        | Expr.Number num -> num
        | Expr.BinOp (f, e1, e2) -> f (Eval env e1) (Eval env e2)
        | Expr.Var v ->
            env
            |> List.tryFind (fun (v_, _) -> v = v_)
            |> function
            | None -> failwith ("Unbound variable: " + v)
            | Some (_, value) -> value
        | Expr.FunApply (f, e) when f.ToLower() = "sin" ->
            Eval env e |> sin
        | Expr.FunApply (f, e) when f.ToLower() = "cos" ->
            Eval env e |> cos
        | Expr.FunApply (f, _) ->
            failwith ("Unknown function: " + f)
```

## 函数绘图器模块

FunctionPlotter 模块基于你先前定义的模块实现绘图功能。它定义了一个 PlotInfo 记录类型，你将使用它来指定函数图的信息——例如公式本身，"sin(cos(x) * x)" 或公式变量 "x"。这必须与你在公式中使用的变量完全匹配。此外，仅支持一个变量——该变量的域（绘图将在其中进行，介于 From 和 To 之间）以及公式的范围（介于 FromY 和 ToY 之间），因此如果需要，你可以“缩放”。

此模块的入口是 Plot 成员，它接受一个 PlotInfo 值，创建一个带有 PictureBox 的新窗口，并绘制给定的函数。

更精细的实现可以进行多种优化，使用更好、更高效的绘图技术，并实现进一步的典型工作，例如计算最佳缩放以消除指定范围和域限制的需要，等等。这些留给你进一步探索。

```
module PlotterClient =
    open System
    open System.Drawing
    open System.Windows.Forms
    open Microsoft.FSharp.Control

    let WIDTH = 500
    let HEIGHT = 500
    let POINTS = 500

    type PlotInfo =
        { Variable : string
          From : float
          To : float
          Precision : float
          ToY : float
          Formula : string }

    // A utility function to evaluate a formula with respect to the given
    // variable assigned with the given value.
    let EvalAt v formula x =
        Evaluator.Eval [(v, x)] formula

    // The function that plots a list of values with respect to a global
    // minimum and maximum. It needs the graphics context of the canvas
    // to draw on.
    let draw min max values (ctx: Graphics) =
        let pen = new Pen(Color.White)
        // Increase range if min==max to 0 .. (max*2)
        let min = if min = max then 0. else min
        let max = if min = max then max * 2. else max

    // Scale values into the box available (with height HEIGHT).
    let scaleY y = float32 HEIGHT - float32 HEIGHT / float32 (max - min) / (y - min)

    // Break the computed values into segments (continuous lines)
    values
    |> List.fold (fun (segments, current) x y ->
        match y with
        | None ->
            (current :: segments, []), x + 1
        | Some y ->
            let sy = y |> scaleY
            if sy > 0. && sy < float32 HEIGHT then
                (segments,
                 PointF(float32 x * float32 WIDTH / float32 POINTS, sy)
                 :: current), x + 1
            else
                (segments, current), x + 1
    ) ([], []) 0
```

