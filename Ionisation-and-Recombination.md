### abc:flag_IR;flag for ionization and recombination, where a,b,c are numbers

### a=0,1

At a=0, recombination temperature is based of the ionisation energy

At a=1, recombination temperature is the initial neutral fraction

### b=0,1,2

At b=0, rates are based on initial neutral fraction

At b=1, rates are based on current neutral fraction

At b=2, rates are calculated according to Rob Ruttons notes (rtsa-notes-2003 (3.36) and (3.37))

### c=0,1,2

At c=0, no ionisation or recombination

At c=1, ionisation and recombination applied based on values of a and b

At c=2, same as c=1 but ionisation and recombination values are saved at each time.