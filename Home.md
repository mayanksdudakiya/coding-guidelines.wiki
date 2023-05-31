Welcome to the coding-guidelines wiki!

1. https://xqsit.github.io/laravel-coding-guidelines/
2. https://spatie.be/guidelines/laravel-php

## My Coding Guidelines List
**1]** Never use hard-coded table names use class instead 

**ex.** `$this->assertDatabaseHas(User::class, []);`


**2]** Never use hard-coded string for comparison 

**ex.** if ($status === 'active') 


**3]** Select only required columns in queries
**4]** Pass only required data to the function, components, etc. It will decrease load of memory