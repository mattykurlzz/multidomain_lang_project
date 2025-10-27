language features: 

# Enums
enums syntax resemble c or rust enums: 
1. they start with `enum` keyword
2. after kyword, goes enum type name needed to declare variables of its type `engine_status_t`
3. unique values names are declared inside curly braces `{}`
4. value names are separated with comma `,`

`
enum engine_status_t {
    WORKING, // == 0
    FAULT, // == 1
    UNDEFINED, // ..and so on
}
`

# Domains separation
domains are separated with different scopes
1. scopes are separated with top-level curly braces `{}`
2. since we are seeking multi-paradigm language, we will need to create interfaces between those. to reference values exposed from another scope, we will need to reference other scopes themselves. Hence, domains should be named. To name a domain, we have to write it's name after opening bracket `{thread_name`
3. apart from domains, where are also threads inside a domain. not all domains should have threading, but the ones who do, have very similar way of operating those threads. The difference is, domains use special names and are top-level, when threads are defined inside domain and have random names

`
{discrete_event
    /* your DE MoC here */
}

{synchronous_reactive

    {code 
        /* some base code */

        {thread1
            /* sketchy things happen here */
        }

        {thread2
            /* other sketchy things happen here */
        }
    }
}
`
nevermind this code scope, we will discuss it later

# Inter-domain variables
domains can share common memory to exchange data. we assume this memory is an array of 32-bit registers
## linking variables to common memory space
### linking simple types
by default, these registers are considered "raw" bits. to use them as variables, we have to bind them to certain types: 
1. to bind these registers to simple types, we use link keyword: 
`
link $1 as i32 a; // link register 1 as int32 to variable a
link $2 as u32 b; // link register 2 as uint32 to variable b
`
by default, links are private so that they cannot be referenced by other domains. if we want to expose them, we have to use `pub` keyword: 
`pub link $3 as i32 c; // link and expose register 3`
other threads still can (for now?) link to those same regs but do not inherit things like type and integration.
2. listed linking: sometimes we need to link array of i32 values. for that we can specify a range of values we want to link `link $(4-6) // link regs 4 to 6`.
and link them against list if ints: `as list[i32]`
`ling $(4-6) as list[i32] coords; // create coords[3] linked against common memory regs`
3. longer variable linking: intuitively, to link longer values, we specify range of registers and type we want we link it against. length of register slice should match 32-bit length of variable: `link ${7-8} as u64 long_d`

### linking complex types
some complex types like floats can be crafted from common memory registers with special function which is created with special keyword `integrate`. to let system know how it should map your complex variable back to registers, you need to delcare `deintegrate`: 
`
link $(10-25) as list[bit] whole; // 16-bit part of fixed point variable
link $(30-45) as list[bit] fractional; // 16-bit fractional part

f32 float_variable; // declaring internal variable; 

// declare integrator for your variable that uses two linked vars
integrate float_variable(whole, fractional) { 
    self = 0; // default value. notice how variable is referenced with "self" keyword
    i16 whole_part = 0;
    u16 frac_part = 0;
    float divisor = 0;

    for b in whole {
        whole_part <<= 1;
        whole_part |= b;
    }
    
    /* ... some other operations over bits and vars */
    
    self = whole_part + float(frac_part) / divisor; 
    /* 
    * whenever bits are updated internally or externally, 
    * float_variable is recalculated with this function
    */
}
`
deintegrate works in the same fashion, but backward, mapping complex variable onto bits: 
`
deintegrate float_variable(whole, fractional) { 
    i16 whole_part = 0;
    u16 frac_part = 0;
    float multiplier = 0;
    
    /* some spooky operations */
    
    for i in range(16) {
        whole[i] = whole_part >> (16 - i) & 1;
        fractional[i] = frac_part >> (16 - i) & 1;
    }
    
    /* 
    * whenever float_variable is updated, 
    * bit values are recalculated with this function
    */
}
`
both `integrate` and `deintegrate` do not invoke each other, otherwise an infinite loop would be created

### inexplixit exposed variable linking
if exposed variable is not linked exlicitly, it will be assigned random unlinked register: 
`pub i32 inexplicitly_linked // will link to something like $28`. Pretty unsafe



## importing linked variables into domain
when some other domain had already linked register to a variable and exposed it, other domains can import it. to do that, they use `import` keyword and specify domain and value names

`import discrete_event::c as c_imported; // import i32 value from discrete_event domain`

# Domain behavior

so far, we've only discussed how domains create variables, interpret them and communicate through them. now it's time we've introduced a space where users can actually write some code and how they can use their domain-specific features for the good of deeds

## Where to write code
inside domain, there is a special scope for that purpose declared like this: 
`
{some_domain

    /* declarations */

    {code
        /* your code here */
    }
}
`

this scope always sees all variables declared inside domain. internal domain vars can be defined inside, they won't be visible anywhere else. 

threads are only created inside this special scope

## Domain-specific features

As i see it, main difference between MoCs is based on how time works for them: while one can react momentarilly to incoming signals but those "moments" only happen rarely. 
Other domain performs some work continuously, etc. 

Funny thing is, domains do not actually decide how they see changes in shared memory: VM is the one who decides. So, user has no control with that, but we can give them at least some tools to let utilize these diferences.

User is given with functions that can block execution unless awaited event happens: 

1. `wait_changed(value)` -- blocks until the value is changed
2. `wait_finished(function)` -- blocks until future is finished, returns whatever awaited function returned

Multithreading sync:
For now, simple two-threads bariers are enough to perform simple threading:
`create_barier()` - returns barier. that barier has field `wait()`. when first thread calls it, it blocks until some other thread will also call it.