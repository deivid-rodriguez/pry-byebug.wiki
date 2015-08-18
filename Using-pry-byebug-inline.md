Since `pry-byebug` have a hard dependency on `pry`, require `pry` is needed.

Sample Code

```rb
require 'pry'
require 'pry-byebug'

def main
  puts "Hello"
  binding.pry # break point here
  puts "World"
end


if __FILE__ == $PROGRAM_NAME
  # Put "main" code here
  main
end
```