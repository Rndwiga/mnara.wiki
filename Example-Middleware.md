The following is an [simple] example middleware to get you started in filtering your routes based on user permissions.

> **Note:** The [Caffeinated Flash](https://github.com/caffeinated/flash) package is in use in the example; substitute as needed.

```php
<?php
namespace App\Http\Middleware;

use Auth;
use Closure;
use Flash;
use Illuminate\Http\RedirectResponse;
use Illuminate\Contracts\Routing\Middleware;

class AuthenticateAdmin implements Middleware
{
	/**
	 * Handle an incoming request.
	 *
	 * @param  \Illuminate\Http\Request  $request
	 * @param  \Closure                  $next
	 * @return mixed
	 */
	public function handle($request, Closure $next)
	{
		if (! Auth::user()->can('access.admin')) {
			Flash::error('Sorry, you do not have the proper permissions.');

			return new RedirectResponse(url('/'));
		}

		return $next($request);
	}
}
```