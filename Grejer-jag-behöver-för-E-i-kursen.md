Saker jag inte kan i programmering

Listor/Array iterera över en lista och göra något med varje sak i listan,

´´´ruby
letters =[“a”,”b”,”c”]
letters each do |letter|
puts letter.upcase
end
´´´

använda index för att kolla på värdet på en position
´´´ruby
letters = [2] #=> “c” #om man skriver 2 retuneras “c”
´´´
´´´ruby
letters <<“d” (“d” hamnar längst bak)
´´´
´´´ruby
letters.insert(0,”a”) ("a" hamnar längst fram och inget tas bort)
´´´
´´´ruby
letters.delete_at(2)
´´´
´´´ruby
letters.pop (tar bort sista)
´´´
´´´ruby
letters.shift (tar bort första)
´´´
´´´ruby