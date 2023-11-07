## Работа приложения от и до
Данные хранятся в БД MongoDB. Для удобной работы и определения схемы данных используется [mongoosejs](https://mongoosejs.com/docs/guide.html).
[REST](https://ru.wikipedia.org/wiki/REST)-Запросы обрабатывает NextJS [Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers).

Браузер открывает страницу `/events`
NextJS запускает на сервере генерацию страницы [`src/app/events/page.tsx`](https://github.com/GoWithMeOrg/go-with-me/blob/main/src/app/events/page.tsx), срабатывает компонент `EventListPage`
Компонент идет за данными в бекенд в функции `getData`:

```tsx
// Получение данных с бекенда (код упрощен)
// sessionId нужен, чтобы показывать события только текущего пользователя
async function getData(sessionId?: string): Promise<{ data: IEvent[] }> {
    // запрос на [/api/events](http://localhost:3000/api/events) [fetch требует абсолютный путь]
    const response = await fetch(`http://localhost:3000/api/events`, {
        headers: { Cookie: `${cookieName}=${sessionId}`},
    });
    return response.json();
}

const EventListPage: NextPage = async () => {
    const cookieStore = cookies();
    const sessionCookie = cookieStore.get(cookieName);

    const response = await getData(sessionCookie?.value);
    return (
        <div>
            <h1>Event List Page</h1>
            <ul>
                {response.data.map((event) => (
                    <li key={event._id}>
                        <Link href={`/events/${event._id}`}>{event.tripName}</Link>
                    </li>
                ))}
            </ul>
            <div>
                <Link href="/events/new">Create New Event</Link>
            </div>
        </div>
    );
};
```




## Хранение данных


## Обработка запросов