# Валидация значений на выбор

Импортируйте Enum и создайте подкласс, наследуемый от str и от Enum.

Унаследовав от str, документы API смогут узнать, что значения должны иметь строковый тип, и смогут правильно отображаться.

Затем создайте атрибуты класса с фиксированными значениями, которые будут доступными допустимыми значениями.

![image](https://user-images.githubusercontent.com/106178214/234472621-4a3a5017-76f2-49b0-a4a8-2748726a69bf.png)

# Redis
`pip install fastapi-cache2[redis]`
startup это ивент при старте приложения

![image](https://user-images.githubusercontent.com/106178214/234472047-96ee66b6-5008-4070-9e60-48e12ba4301f.png)
# Annotated

    gt: >
    ge: >=
    lt: <
    le: <=

например:
`size: Annotated[float, Query(gt=0, lt=10.5)]`

