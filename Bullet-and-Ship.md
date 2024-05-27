<div dir="rtl">

در این بخش فایل های bullet.h و ship.h را بررسی میکنیم.

***
<div dir="ltr">

```c
enum bullet_direction
{
    BULLETDIRECTION_UP = 0,
    BULLETDIRECTION_DOWN
};

struct bullet
{
    vec2_t pos;
    enum bullet_direction direction;
};
```

</div>
<p dir="rtl">
enum bullet_direction برای تعین جهت تیر است.
</p>
<p dir="rtl">
struct bullet حاوی vec2_t pos که برای تعیین مکان فعلی تیر و enum bullet_direction direction می باشد.
</p>

***
<div dir="ltr">

```c
enum ship_direction
{
    SHIPDIRECTION_UP = 0,
    SHIPDIRECTION_RIGHT,
    SHIPDIRECTION_LEFT,
    SHIPDIRECTION_DOWN
};
```

</div>
<p>
تعیین جهت هواپیما.
</p>

***
<div dir="ltr">

```c
enum ship_body
{
    SHIPBODY_CENTER = 0,
    SHIPBODY_LEFT,
    SHIPBODY_RIGHT,
    SHIPBODY_TOP
};

struct ship {
    vec2_t body[SHIP_BODY_SIZE];
    u8_t hp;
    float fire_rate;

    vec(bullet, bullets, MAX_NR_BULLETS_PER_SHIP); // here we used vec to initialize an array of bullets

    struct runner* runner;
    u8_t is_me;
};
```

</div>
<p>enum ship_body به ما در index کردن مختصات بدنه هواپیما کمک می کند.</p>
<p>u8_t hp برای ذخیره کردن جان (hitpoint) هواپیما.</p>
<p>float fire_rate نشان دهنده ی سرعت تیر زدن هواپیما است.</p>
<p>از generic_vector برای ساختن آرایه ای از bullet ها استفاده شده است.</p>
</div>