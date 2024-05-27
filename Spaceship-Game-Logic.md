<div dir="rtl">

<p>
تابع game_init وظیفه ی initialize کردن بازی و تمامی چیزهایی که بازی نیاز دارد را بر عهده دارد.
</p>
<div dir="ltr">

```c
renderer_init();

keyboard_init(F_CPU, 9600);

runner_pool_init(&pool);
```
</div>
<p>
renderer یک api کاملا مستقل برای استفاده ی راحت از ماتریس ها است.
</p>
<p>
keyboard با استفاده از uart به ما امکان دریافت ورودی از کیبرد را می دهد.
</p>
<p>
برای استفاده از interval و اجرای چندین تابع در interval های مختلف به یک pool نیاز داریم.
پس آنرا initialize می کنیم.
</p>
<div dir="ltr">

```c
sei();
```

</div>
<p>interrupt flag را set می کنیم</p>
<div dir="ltr">

```c
ship_create(&game.me, PLAYER_INIT_POS, PLAYER_MAX_HP, PLAYER_BASE_FIRE_RATE, 0);
```
</div>
<p>
هواپیمای خودمان را میسازیم.
</p>
<div dir="ltr">

```c
for (i = 0; i < INITIAL_NR_ENEMIES; i++)
    spawn_enemy_ship(&game);
```
</div>
<p>
هواپیماهای دشمن را میسازیم.
</p>
<div dir="ltr">

```c
void ship_draw(struct ship* ship)
{
    int i;
    struct bullet* bullet;

    renderer_set_data_arr(ship->body, SHIP_BODY_SIZE);

    vec_for_each(bullet, ship->bullets, bullet, i, MAX_NR_BULLETS_PER_SHIP)
    {
        if (!bullet) continue;
        renderer_set_data(bullet->pos.x, bullet->pos.y, ON);
    }
}

void game_render(void)
{
    int i;
    struct enemy_ship* enemy;
    renderer_clear_data();
    ship_draw(&game.me);
    vec_for_each(enemy_ship, game.enemies, enemy, i, MAX_NR_ENEMIES)
    {
        if (!enemy) continue;
        ship_draw(&enemy->ship);
    }
    renderer_draw();
}
```
</div>
<p>
این تابع برای نمایش اطلاعات بازی است.
هواپیمای خودمان و تیر هایش, هواپیماهای دشمن و تیر هایشان.
</p>
</div>