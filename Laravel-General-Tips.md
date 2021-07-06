== Lazy Load ==

* IF YOU ARE NOT INSIDE A RESOURCE, BECAUSE WILL A QUERY FOR EACH ROW
Instead of doing this:
<syntaxhighlight>
$purchase = Purchase::where('id', $id)->with('details')->first();
$purchase->details
</syntaxhighlight>

Do this:
<syntaxhighlight>
$purchase = Purchase::where('id', $id)->first();
$purchase->details
</syntaxhighlight>

Laravel will query the details when/if you need to use the details

== Eloquent ==

Simplify with eloquent:

before:
<syntaxhighlight>
$result = Transfer::where('id', $id)->get();
$result[0]
</syntaxhighlight>

after:
<syntaxhighlight>
$result = Transfer::find($id);
$result
</syntaxhighlight>
https://laravel.com/docs/8.x/eloquent-collections#method-find
