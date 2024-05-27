<div dir="rtl">
در این بخش فایل generic_vector.h مورد بررسی قرار می گیرد.

***
این فایل حاوی ماکرو (macro) هایی است که برای ما کار کردن با آرایه ها را راحت تر می کنند.
<div dir="ltr">

```c
#define c(ptr, type, member) (type*)((char*)ptr - ((size_t)(&((type*)0)->member)))
```

</div>
این ماکرو به ما struct ی که حاوی ptr مورد نظر است را می دهد, که در تابع item##_vec_remove مورد استفاده قرار گرفته است.

***
<div dir="ltr">

```c
#define struct_vec_item(item)   \
struct item##_vec_item          \
{                               \
    struct item item;           \
    bool empty;                 \
}
```

</div>
<p>
در اینجا item همان struct ی هست که میخواهیم برای آن آرایه را تعریف کنیم.
بعنوان مثال اگر برای struct ship بخاهیم اینکار را انجام دهیم میتوانیم بنویسیم:
</p>
<div dir="ltr">

```c
// create our struct
struct ship {
    char name[20];
};
// create ship_vec_item using struct_vec_item macro
struct_vec_item(ship);
// how to use it
int main()
{
    ship_vec_item item;
    item.ship = create_ship("my_ship"); // type of item.ship is struct ship
    item.empty = 0; // this is a boolean telling us if this item is valid or not
                    // if empty == 0 (which means item is not empty) it is valid
                    // if empty == 1 (which means item is empty) it is not valid
}
```

</div>

***
<div dir="ltr">

```c
#define vec(item, name, max_size)       \
struct item##_vec_item name[max_size]

#define vec_of_ptr(item, name, max_size)        \
struct item##_vec_item* name[max_size]
```

</div>
<p>
این دو ماکرو برای ما آرایه ای از item##_vec_item (یا پوینتری به آن) ها را declare می کنند.
</p>

***
<div dir="ltr">

```c
#define vec_for_each(item, name, tmp, i, max_size)              \
for (i = 0; i < max_size && ({ tmp = name[i].empty ? 0 : &name[i].item; 1; }); i++)
```

</div>
<p>
با استفاده از این ماکرو می توانیم در آرایه ای که از vec گرفتیم پیمایش کنیم.
</p>
<p>
باید حتما قبل اینکه از tmp استفاده کنیم از موجودیت آن مطمین شویم.
مثال:
</p>
<div dir="ltr">

```c
vec(ship, ships, 5); // define an array of type ship with max size of 5 and name of ships ^^

int i;
ship* ship_iterator;
vec_for_each(ship, ships, ship_iterator, i, 5)
{
    if (!ship_iterator) continue;
    // code logic
    // ship_iterator->fly_like_an_eagle();
}
```

</div>

***
ماکرو DEFINE_VEC_METHODS توابعی برای کار کردن با این آرایه را میسازد.
</div>