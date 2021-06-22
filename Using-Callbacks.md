# Using callbacks

Callbacks are implemented by giving a loop name and a block to the parser. After each element of the loop is parsed, the element will be passed to the the block and then discarded.

Example using:

```
require 'ruby-prof';require 'x12';
parser = X12::Parser.new('834.xml');
parser.parse('834', File.read("my/large/Enroll834.txt"), "R2000") do |record|
  puts "first name = #{record.L2100A.NM1.NameFirst}, last name = #{record.L2100A.NM1.NameLastOrOrganizationName}"
  ... process my record
end
