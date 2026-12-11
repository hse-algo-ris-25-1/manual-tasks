# Задание 5 вариант 2
## Задание 5.1
Среди всех процессов сравниваем максимальный по длительности и среднее арифметическое (округленное вверх). Для нашего варианта Max = 12, Ср.ар. = 8. Затем, берем большее число, это будет минимальным возможным временем выполнения всех задач. Следовательно, первому исполнителю даем самую большую задачу, в нашем случае это задача A. Остальные задания распределяем, по оставшимся исполнителям ленточным способом, давая им макcимальное количество задач, так чтобы суммарное время не превышало 12.
### Дигармма Ганта
``` mermaid
block-beta
    columns 14

    I1["Исп. 1"]:2 A["A"]:12
    space:2 n1["12"]:12

    I2["Исп. 2"]:2 B["B"]:6 C["C"]:5 D2["D"]:1
    space:2 n2["6"]:6 n3["11"]:5 n4["12"]:1

    I3["Исп. 3"]:2 D3["D"]:3 E["E"]:3 F["F"]:2 space:4
    space:2 n5["3"]:3 n6["6"]:3 n7["8"]:2 space:4

    I4["Исп. 4"]:2 idle["простой"]:12

    classDef a fill:#ffadad,stroke:#333,color:#000
    classDef b fill:#ffd6a5,stroke:#333,color:#000
    classDef c fill:#fdffb6,stroke:#333,color:#000
    classDef d fill:#caffbf,stroke:#333,color:#000
    classDef e fill:#9bf6ff,stroke:#333,color:#000
    classDef f fill:#bdb2ff,stroke:#333,color:#000
    classDef off fill:#ddd,stroke:#333,color:#000
    classDef num fill:none,stroke:none

    class A a
    class B b
    class C c
    class D2,D3 d
    class E e
    class F f
    class idle off
    class n1,n2,n3,n4,n5,n6,n7 num
```

## Задание 5.2

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| Первый этап | 9 | 2 | 8 | 1 | 4 | 5 | 7 | 13 |
| Второй этап | 11 | 3 | 6 | 4 | 1 | 7 | 4 | 14 |

### Разделение на группы
Группа 1 - Первый этап короче второго
Группа 2 - Второй этап короче первого

Группа 1: A, B, D, F, H
Группа 2: C, E, G
### Сортировака в группах
В группе 1 сортировка по возрастанию первого этапа, в группе 2 сортировка по убыванию второго этапа. 
Группа 1: D, B, F, A, H
Группа 2: C, G, E

### Соединяем группы
Получаем: D - B - F - A - H - C - G - E

### Сосотавление диаграммы Ганта
Из полученной последовательности заданий берем первое, тоесть D и калдем на первый конвеер, затем, как только его этап (Первый этап) подошел к концу кладем его на второй, а на первый кладем следующий (В). 

Диграмма в 2 лании, 
### Диаграмма Ганто
``` mermaid
block-beta
    columns 61

    space:6 n1["1"]:1 n2["3"]:2 n3["8"]:5 n4["17"]:9 n5["30"]:13 n6["38"]:8 n7["45"]:7 n8["49"]:4 space:6

    L1["Этап 1"]:6 D1["D"]:1 B1["B"]:2 F1["F"]:5 A1["A"]:9 H1["H"]:13 C1["C"]:8 G1["G"]:7 E1["E"]:4 space:6

    L2["Этап 2"]:6 space:1 D2["D"]:4 B2["B"]:3 F2["F"]:7 space:2 A2["A"]:11 space:2 H2["H"]:14 C2["C"]:6 G2["G"]:4 E2["E"]:1

    space:7 m1["5"]:4 m2["8"]:3 m3["15"]:7 space:2 m4["28"]:11 space:2 m5["44"]:14 m6["50"]:6 m7["54"]:4 m8["55"]:1

    classDef d fill:#ffadad,stroke:#333,color:#000
    classDef b fill:#ffd6a5,stroke:#333,color:#000
    classDef f fill:#fdffb6,stroke:#333,color:#000
    classDef a fill:#caffbf,stroke:#333,color:#000
    classDef h fill:#9bf6ff,stroke:#333,color:#000
    classDef c fill:#a0c4ff,stroke:#333,color:#000
    classDef g fill:#bdb2ff,stroke:#333,color:#000
    classDef e fill:#ffc6ff,stroke:#333,color:#000
    classDef num fill:none,stroke:none

    class D1,D2 d
    class B1,B2 b
    class F1,F2 f
    class A1,A2 a
    class H1,H2 h
    class C1,C2 c
    class G1,G2 g
    class E1,E2 e
    class n1,n2,n3,n4,n5,n6,n7,n8,m1,m2,m3,m4,m5,m6,m7,m8 num
```