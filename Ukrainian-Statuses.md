# Розділ 3: Стани

Позначки стану крафту пояснюють, що робить вибраний CPU або що його зараз
блокує. Почніть згори й відкрийте першу позначку, яку бачите:

1. [Немає місця](Ukrainian-Status-No-Space)
2. [Без провайдера](Ukrainian-Status-No-Provider)
3. [Немає енергії](Ukrainian-Status-No-Power)
4. [Немає каналу](Ukrainian-Status-No-Channel)
5. [Заблоковано](Ukrainian-Status-Locked)
6. [Вхід заблоковано](Ukrainian-Status-Input-Blocked)
7. [Немає приймача](Ukrainian-Status-No-Target)
8. [Очікування](Ukrainian-Status-Waiting)
9. [ЗАТРИМКА](Ukrainian-Status-Delayed)
10. [Даних ще немає](Ukrainian-Status-No-Data-Yet)
11. [Оцінка TTC на кшталт ~12 с](Ukrainian-Status-Estimated)

У плані крафту перед запуском є окремий діагноз: [Циклічне](Ukrainian-Status-Recurrent).
Він означає доведену самозалежність рецептів, а не спільний пріоритет зі станами
виконуваного завдання вище.

Порядок важливий. `Немає місця` стосується вже збереженого результату. Решта
блокувальних позначок стосується запланованих партій; активна партія того самого
рядка може завершитися. Мод показує спостережену умову, а не діагноз конкретної
машини.

[Вступ](Ukrainian) | [Розділ 1](Ukrainian-Getting-Started) |
[Розділ 2: Можливості](Ukrainian-Features) | [Діагностика затримок](Ukrainian-Feature-Delay-Diagnostics)
