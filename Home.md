Welcome to the Takeaway-challenge wiki!

Code Review
-----------

The checkout and dish classes look fine, although you could go for a private attr_writers for any variable setting you do - overkill perhaps?

Your ternary statements in inventory and order are taking you way over the 80 character limit.  In order I would change them to use guard clauses like this:


```ruby
  def add_dish(dish, quantity, from)
    fail "Sorry. There are only #{from.list[dish]} #{dish.name}s left" if quantity > from.list[dish]
    @basket[dish] = quantity
  end
```

You could also be using private attr_writers in this class if you fancied.

Overall the specs look okay - you could be using rspec 'subject', but hey :-)

Bigger picture - why is checkout removing dishes from the inventory?  Shouldn't they be being removed from the basket?  I guess the inventory is the stock that the restaurant stores?  Does the takeaway challenge specify that you actually need one of those?

This is where a feature test - even just a manual one in irb - would really really help


Also I ran rubocop and reek on your repo - looks okay.  I'd ignore the IrresponsibleModule issue from reek, but the other things would be good for you to reflect on

```sh
→ rubocop -DS
Inspecting 11 files
......C.CC.

Offenses:

spec/checkout_spec.rb:11:35: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(checkout.basket).to eq({ burger => 2, chips => 2 })
                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
spec/inventory_spec.rb:14:34: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(inventory.list).to eq({ burger => 25, chips => 100 })
                                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
spec/inventory_spec.rb:20:34: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(inventory.list).to eq({ burger => 40 })
                                 ^^^^^^^^^^^^^^^^
spec/inventory_spec.rb:26:34: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(inventory.list).to eq({ burger => 15 })
                                 ^^^^^^^^^^^^^^^^
spec/inventory_spec.rb:41:34: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(inventory.menu).to eq({ 'burger' => 3, 'chips' => 1 })
                                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
spec/order_spec.rb:15:32: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(order.basket).to eq({ burger => 2 })
                               ^^^^^^^^^^^^^^^
spec/order_spec.rb:25:32: C: Style/BracesAroundHashParameters: Redundant curly braces around a hash parameter.
    expect(order.basket).to eq({ burger => 1 })
                               ^^^^^^^^^^^^^^^

11 files inspected, 7 offenses detected
[tansaku@Samuels-MacBook-Pro:~/Documents/Github/MakersAcademy/Students/March2015/Guillame/Takeaway-challenge (master)]$ 
→ reek -U
./lib/checkout.rb -- 1 warning:
  [1]:Checkout has no descriptive comment (IrresponsibleModule) [https://github.com/troessner/reek/wiki/Irresponsible-Module]
./lib/dish.rb -- 1 warning:
  [1]:Dish has no descriptive comment (IrresponsibleModule) [https://github.com/troessner/reek/wiki/Irresponsible-Module]
./lib/inventory.rb -- 2 warnings:
  [1]:Inventory has no descriptive comment (IrresponsibleModule) [https://github.com/troessner/reek/wiki/Irresponsible-Module]
  [15, 15, 15]:Inventory#remove_dish calls @list[dish] 3 times (DuplicateMethodCall) [https://github.com/troessner/reek/wiki/Duplicate-Method-Call]
./lib/order.rb -- 4 warnings:
  [1]:Order has no descriptive comment (IrresponsibleModule) [https://github.com/troessner/reek/wiki/Irresponsible-Module]
  [9, 9]:Order#add_dish calls from.list 2 times (DuplicateMethodCall) [https://github.com/troessner/reek/wiki/Duplicate-Method-Call]
  [9, 9]:Order#add_dish calls from.list[dish] 2 times (DuplicateMethodCall) [https://github.com/troessner/reek/wiki/Duplicate-Method-Call]
  [13, 13, 13]:Order#remove_dish calls @basket[dish] 3 times (DuplicateMethodCall) [https://github.com/troessner/reek/wiki/Duplicate-Method-Call]
8 total warnings
```
