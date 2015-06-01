### Interactive editor

You can try NianioLang inside Chrome browser at http://www.atinea.pl/kolko/nl/nl.html .

Currently this site works only in Chrome and there are a few buttons in Polish:

    Sprawdź   -> Check
    Uruchom   -> Run
    Zrób krok -> Step
    Edytuj    -> Edit
    Biegnij / Czekaj -> Run / Wait

    TODO: move interactive editor to github (small).
    TODO: fix IE and Firefox issues (small).

### Hello World

    use console;
    
    def test::main() {
    	console::print('Cześć!');
    }

Functions are either private or public. Public function are prefixed with module name. There are no magic identifier resolution rules. Either you call private function inside your module or a public function. If you call a public function from within its module then you are still required to prefix it with module name.

We do not want any magic in NianioLang.

### Let's draw something

	def test::drawing() {
		return [
			{shape => :circle({p => {x => 4, y => 4}, r => 4}), color => '@'},
			{shape => :rect({p1 => {x => 3, y => 2}, p2 => {x => 7, y => 6}}), color => '^'},
			{shape => :rect({p1 => {x => 5, y => 4}, p2 => {x => 8, y => 6}}), color => '+'}
		];
	}

As you can see drawing in NianioLang is easy. What you can also notice in our interactive editor is that PrettyPrinter requires some minor fixes when handling multiline expressions. You are very welcome to fork and pull request with necessary fixes.

    TODO: repair PrettyPrinter (medium).

There are 4 types of values in NianioLang. :

1. *Simple* type. It's just an array of bytes. You can use them as strings, numbers, UTF-8 encoded unicode strings. It is important to notice that it's operation that defines how a simple type is treated. `34` and `'34'` are exactly the same values. In our example coordinate and radius are simple values and color is a simple value.
2. *Array*. It's just an array and you declare it with square brackets and commas. In the example our drawing is an array of elements.
3. *Record*. It can be a record with fields or a hash or a dictionary. Conceptually this is a simple to value mapping. In the example elements are records of shape and color. Point is a record with x and y coordinates.
4. *Variant*. It is a label (simple) and an optional value. With define it with color, identifier and optional value in parenthesizes. In the example shapes are defined using variants. Each shape is either `:rect` or `:circle`. Each shape has a different set of attributes, which are defined as records.

### Rendering engine

Our drawing is beautiful and we quickly embrace the expressiveness of NianioLang, but... Having some non-programmer friends we would like them to be impressed as well with our art. This is why we need to create a rendering engine for humans:

	def test::render(w, h, d) {
		rep var y (h) {
			rep var x (w) {
				var color = '.';
				fora var elem (d) {
					if (inside_shape({x => x, y => y}, elem->shape)) {
						color = elem->color;
					}
				}
				console::print(color);
			}
			console::println();
		}
	}

We have a function that takes 3 arguments - width, height and drawing. `rep` is a loop from `0` to `n-1`. There is a C like `for` as well but 90% of loops are `0..n-1`. This shows how we would like NianioLang to develop. NianioLang is not a derivation of an idea. It is a derivation of use-cases with a very strong idea in it's core. So we have a `rep`. `fora` is a for-each loop for arrays. Yes - there is `forh` as well for hashes.

As you can see, there is also an extensive IO library, suitable for drawing ;) Do not try to apply arguments to println though.

This was easy, but we are missing `inside_shape` function. And here the tricky part begins:

	def inside_shape(p, shape) {
		match (shape) case :rect(var r) {
			return p->x >= r->p1->x && p->y >= r->p1->y && p->x < r->p2->x && p->y < r->p2->y;
		} case :circle(var c) {
			c->p->x -= p->x;
			c->p->y -= p->y;
			return c->p->x * c->p->x + c->p->y * c->p->y <= c->r * c->r;
		}
	}

If you are familiar with C or Java only then your mind might explode if you see a `match` instruction. This is a special branching instruction for variants. It does two thing - one is branching based on variant element and the second one if extraction of value from variant.

There is a second tricky element in the circle branch demonstrated. See these two ugly assignment instructions?

		c->p->x -= p->x;
		c->p->y -= p->y;

Of course we should have declared two new variable, but this assignment is important to demonstrate two core elements of NianioLang:

1. All arguments are passed by values. So in this example we do not modify the basic shape.
2. We can use complex LValues to modify variables. Here we modify `c` variable twice.

