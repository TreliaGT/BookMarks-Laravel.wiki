` DB::table('users')->insert([
            'name' => 'Admin',
            'email' => 'admin@localhost.com',
            'password' => bcrypt('APassword!'),
        ]);

DB::table('users')->insert([
            'name' => 'UserAdmin',
            'email' => 'Useradmin@localhost.com',
            'password' => bcrypt('UAPassword!'),
        ]);

 DB::table('users')->insert([
            'name' => 'SnowWhite',
            'email' => 'SnowWhite@localhost.com',
            'password' => bcrypt('SnowWhite'),
        ]);

 DB::table('users')->insert([
            'name' => 'EvilQueen',
            'email' => 'EvilQueen@localhost.com',
            'password' => bcrypt('EvilQueen'),
        ]);`
