With the `/math` command you can execute arithmetical expressions in your Minecraft instance.

**Basic operations are supported, for example:**
* `/math 5+3` returns `8`;
* `/math 5-3` returns `2`;
* `/math 5*3` returns `15`;
* `/math 5/3` returns `1.66666666667`.

However, you can do much more.
What you're writing in the expression is **pure JavaScript** so you can make use of the **Math** helper class.
So, for example:

* `/math Math.sqrt(9)` returns `3` (Square Root);
* `/math Math.pow(10, 3)` returns `1000` (10 to the power of 3).

All the supported Math operations can be found [here](https://www.w3schools.com/js/js_math.asp)
