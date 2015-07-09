A good source of examples are in the test directories:
* [Hypothesis-API/t](https://github.com/bbarker/Hypothesis-API/tree/master/t)
* [Hypothesis-API/xt](https://github.com/bbarker/Hypothesis-API/tree/master/xt)

## Search

### Retrieve all results

This can be done by passing `limit => 'Infinity'`:

```perl

#!/usr/local/bin/perl -w

use strict;
use Hypothesis::API;

my $H = Hypothesis::API->new;

my $limit = 'Infinity';
my $pg_size = 100;
my $user = 'judell';
my $result_iter = $H->search({limit => $limit, user => $user}, $pg_size);
my @top_items;
while ( my $item = $result_iter->() ) {
    push @top_items, $item;
    print $item->{'id'}, "\n";
}
if (@top_items != $limit) {
    warn("Received $#top_items items instead of $limit items.");
}

my @unique = do { my %seen; grep { !$seen{$_}++ }  @top_items };
#my @unique = keys { map { $_ => 1 } @top_items }; # requres Perl 5.14+
if (@top_items != @unique) {
    warn "Duplicate items returned: only $#unique/$limit unique items.";
} else {
    print "Received $limit items.\n";
}
```