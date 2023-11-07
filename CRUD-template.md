## Работа приложения от и до
Данные хранятся в БД MongoDB. Для удобной работы и определения схемы данных используется [mongoosejs](https://mongoosejs.com/docs/guide.html).
[REST](https://ru.wikipedia.org/wiki/REST)-Запросы обрабатывает NextJS [Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers).


## 
Браузер открывает страницу `/events`
NextJS запускает на сервере генерацию страницы [`src/app/events/page.tsx`](https://github.com/GoWithMeOrg/go-with-me/blob/main/src/app/events/page.tsx), срабатывает компонент `EventListPage`
Компонент идет за данными в бекенд в функции `getData`:

```tsx
// Получение данных с бекенда (код упрощен)
// sessionId нужен, чтобы показывать события только текущего пользователя
async function getData(sessionId?: string): Promise<{ data: IEvent[] }> {
    // GET запрос на [/api/events](http://localhost:3000/api/events) [fetch требует абсолютный путь]
    // GET можно не указывать, это значение по умолчанию
    const response = await fetch(`http://localhost:3000/api/events`, {
        headers: { Cookie: `${cookieName}=${sessionId}`},
    });
    return response.json();
}

const EventListPage: NextPage = async () => {
    const cookieStore = cookies();
    const sessionCookie = cookieStore.get(cookieName);
    // нужно прокинуть cookie на сервер-сайд
    const response = await getData(sessionCookie?.value);
    return (
        {response.data.map((event) => (<li key={event._id}><Link href={`/events/${event._id}`}>{event.tripName}</Link></li>))}
    );
};
```

### Обработка запросов
Запрос `GET http://localhost:3000/api/events` обрабатывается в
[`src/app/api/events/route.ts`](https://github.com/GoWithMeOrg/go-with-me/blob/main/src/app/api/events/route.ts)

```ts
// /api/events
// READ
export async function GET(request: NextRequest) {
    // нужно установить соединение с БД, 
    // смотри https://github.com/GoWithMeOrg/go-with-me/blob/main/src/database/mongooseConnect.ts
    await mongooseConnect();

    // Хеллер чтобы из запроса получить ID пользователя
    // next-auth сохраняет session-cookie
    // см в dev tools браузера Application => Cookies
    const currentSessionUserId = await getUserId(request);

    // показываем ошибку, если не залогинен
    if (!currentSessionUserId) {
        return NextResponse.json(
            {
                error: "User not found",
            },
            {
                status: 403,
                statusText: "User not found",
            },
        );
    }

    // Получаем пользователя из БД (см ниже про EventModel)
    const eventsOfSessionUser = await EventModel.find({ organizerId: currentSessionUserId });

    // отправляем в браузер ответ
    // будет обработан в getData компонента EventListPage
    return NextResponse.json({
        data: eventsOfSessionUser,
        error: null,
    });
}
```

### Хранение данных
Данные хранятся в mongoDB в виде коллекций документов. В JS можно представь  
Для работы с данными используются модели.

`EventModel` отвечает за работу с `events`

```ts
// Определяем схему (будет использоваться для валидации)
// https://mongoosejs.com/docs/schematypes.html
const EventSchema = new Schema<IEvent>(
    {
        organizerId: {
            type: Schema.Types.ObjectId,
            required: true,
        },
        tripName: {
            type: String,
            required: true,
        },
        description: String,
        isPrivate: Boolean,
        startDate: Date,
        endDate: Date,
    },
    {
        timestamps: true,
    },
);

export default mongoose.model<IEvent>("Event", EventSchema);
```

CRUD для моделей https://mongoosejs.com/docs/models.html



