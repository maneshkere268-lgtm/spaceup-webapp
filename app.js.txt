const Telegram = window.Telegram.WebApp;
Telegram.expand();

function sendAction(action, items=[]) {
    const payload = { action, items };
    Telegram.sendData(JSON.stringify(payload));
}

function openRocket() {
    const items = prompt(Введите имя предмета для ракеты);
    if (items) sendAction(rocket, [items]);
}

function openCraft() {
    const items = prompt(Введите имена предметов через запятую для крафта (3-10));
    if (items) sendAction(craft, items.split(,).map(i = i.trim()));
}
