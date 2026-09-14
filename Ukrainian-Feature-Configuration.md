# Налаштування

На всіх завантажувачах використовується `ae2craftingtime-common.toml`.

- `enabled` вмикає профілювання та серверну статистику.
- `showInTree` керує позначками, підказками й кліками Crafting Tree на
  підтримуваних версіях до 26.
- `showChatMessages` керує подробицями й підтвердженням скидання, але не блокує
  саме скидання.
- `maxSamples` зберігає 1–100 зразків; типове значення — 10.
- `outlierMultiplier` приймає 1.0–1000.0; типове значення — 4.0.

Наприклад, `maxSamples = 20` збереже довшу недавню історію. Після зміни вікна
зразків або межі викидів перезапустіть гру чи сервер. У Fabric некоректні
значення лишають поточне або типове значення, а числа за межами діапазону
обрізаються. Forge і NeoForge використовують власну перевірку конфігурації.

![Crafting Tree з увімкненим TTC](images/features/crafting-tree-tooltip.png)

*Тестова підказка показує відображення Crafting Tree, яким керує `showInTree`.*

[Назад: Збережена історія](Ukrainian-Feature-Saved-History) | [Можливості](Ukrainian-Features) |
[Далі: AE2: Crafting Tree](Ukrainian-Feature-Crafting-Tree) | [Достовірність](Ukrainian-Feature-Confidence)
