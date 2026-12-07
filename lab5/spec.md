## Компоненти

| Компонент | Де | Що робить | Звідки взявся |
|---|---|---|---|
| UI | у межах | веб-інтерфейс: Клієнт обирає гітари й оплачує, Менеджер змінює статус і залишок | актори Клієнт і Менеджер (лаба 2), NFR-3 і NFR-4 про браузери та мову |
| API | у межах | приймає запити від UI (payOrder, getOrderStatus, changeStatus) і передає їх OrderService | UC-3, UC-4, UC-5 (лаба 2); перший виклик у sequence (лаба 3) |
| OrderService | у межах | керує замовленням і його статусом, організовує оплату | учасник OrderService (лаба 3); сутності Order, OrderItem (лаба 1) |
| StockService | у межах | перевіряє й зменшує залишок гітар | учасник StockService (лаба 3); Guitar.stockQuantity (лаба 1) |
| База даних | у межах | зберігає Customer, Order, OrderItem, Guitar, Brand | ER-модель (лаба 1) |
| PaymentService | зовні | підтверджує або відхиляє оплату | актор Платіжний сервіс (лаба 2), повідомлення requestPayment, confirmPayment, declinePayment (лаби 3-4) |
| SmsGateway | зовні | надсилає Клієнту сповіщення | повідомлення notifyClient (лаби 3-4) |
| Служба доставки | зовні | приймає відправлення після статусу shipped | актор Служба доставки, UC-7 і UC-8 (лаба 2) |

Окремий компонент Data Access не виділяємо: сервіси звертаються до бази даних напряму через її інтерфейси. Для системи такого розміру окремий шар був би зайвим ускладненням.

## інтерфейси
### UI
Надає: нічого (це точка входу для Клієнта й Менеджера)
Потребує: від API: payOrder(orderId), getOrderStatus(orderId), updateStatus(orderId, status)

### API
Надає: payOrder(orderId), getOrderStatus(orderId), updateStatus(orderId, status)
Потребує: від OrderService: payOrder(orderId), getOrderStatus(orderId), updateStatus(orderId, status)

### OrderService
Надає: payOrder, getOrderStatus, updateStatus, confirmPayment, declinePayment,
       deliveryConfirmed(orderId)
Потребує: від StockService: checkStock, decreaseStock
          від PaymentService: requestPayment
          від SmsGateway: notifyClient
          від Служби доставки: shipOrder
          від бази даних: доступ до Order, OrderItem, Customer

### StockService
Надає: checkStock(guitarId, quantity), decreaseStock(guitarId, quantity)
Потребує: від бази даних: readGuitar, saveGuitar

### PaymentService (зовнішній)
Надає: requestPayment(orderId)
Потребує: нічого з нашої системи. Відповідь повертає викликом
          confirmPayment(orderId) або declinePayment(orderId) в OrderService

### SmsGateway (зовнішній)
Надає: notifyClient(orderId, message)
Потребує: нічого

### Служба доставки (зовнішня)
Надає: shipOrder(orderId)
Потребує: нічого з нашої системи. Повідомляє про доставку викликом
          deliveryConfirmed(orderId) в OrderService

### База даних
Надає: доступ до Customer, Order, OrderItem, Guitar, Brand (лаба 1)
Потребує: нічого

## Межа системи

У межах системи (наші компоненти):
- UI
- API
- OrderService
- StockService
- База даних

Поза межами (зовнішні інтеграції):
- PaymentService: оплата, ми викликаємо requestPayment, він відповідає confirmPayment / declinePayment
- SmsGateway: сповіщення Клієнта (notifyClient)
- Служба доставки: приймає відправлення після статусу shipped (UC-8)

## Критерії прийняття

1. Кожен виклик має однакову назву в усіх інтерфейсах і на діаграмі (зокрема updateStatus, без changeStatus).
2. Кожен інтерфейс має provided-кінець (хто надає) і required-кінець (хто потребує);
3. Підпис на стрілці містить лише назву виклику, без повторення параметрів, діаграма читабельна: назви інтерфейсів не накладаються, зовнішні компоненти розміщені з різних боків від системи»
4. Межа системи: UI, API, OrderService, StockService, База даних всередині; PaymentService, SmsGateway, Служба доставки поза рамкою.
5. Кожен компонент і залежність трасується до лаб 1-4 (колонка «Звідки взявся»).
6. Усі виклики з розділу «Інтерфейси» присутні на діаграмі, і жодного зайвого.
