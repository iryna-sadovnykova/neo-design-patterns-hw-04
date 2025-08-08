Приклади застосування породжувальних патернів: Одинак, Будівельник та Прототип.

## Запуск проєкту

### Встановлення залежностей
```bash
npm install
```

### Запуск з різними провайдерами

**Stripe (за замовчуванням):**
```bash
npx ts-node src/main.ts stripe
```

**PayPal:**
```bash
npx ts-node src/main.ts paypal
```

**Apple Pay:**
```bash
npx ts-node src/main.ts apple
```

**Без аргументу (Stripe за замовчуванням):**
```bash
npx ts-node src/main.ts
```