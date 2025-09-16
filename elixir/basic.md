## Pattern Matching

### Pattern matching on Lists
while you will be often using Enum and Stream modules with lists, 
here are some common patterns you might use 

```ex
    
    def test(data) do
        role = :mother
        case data do
            [] -> :empty_list
            [hd] -> :only_one_element
            [hd,hd] -> :two_duplicate_elements
            [hd|tl] -> :atleast_one_element
            [hd,b|tl] -> :atleast_two_elements
            [hd|_tl] when is_integer(hd) -> :match_on_type
            [hd|_tl] when is_struct(hd,Person) -> :match_on_struct
            [%Person{age: age,name: name}|_tl] -> :match_on_struct
            [%Person{age: age,name: name,role: :father}|_tl] -> :match_on_constant_val
            [%Person{age: age,name: name,role: ^role}|_tl] -> :match_on_dynamic_val
            [[a_00,a_01],[a_10,a_11]] -> :nested_lists 
        end
    end

```

### Pattern matching on maps

There is not much to pattern matching on maps (in my opinion) we just assert the key exists,
note that it is "atleast" that key exists so %{} matches on all maps , also all structs are maps so be aware of that .
```ex

    # will match only if empty map
    def test(data) when is_map(data) and map_size(data) == 0 do
        %{}
    end

    # will match if data is person
    def test(data = %Person{}) do
        data
    end

    # will match if inp contains keys "a" and "b"
    def test(%{"a" => a,"b" => b} = inp) do
        inp
    end

    # match on fixed value 
    def test(%{"role" => "father","child" => child}) do
        child
    end

```

---


### Stream and Enum
Found this useful resource for beginners https://angelika.me/elixir-enum-cheatsheet/


### Debugging with `IO.inspect` and `tap`

```ex
    #print text 
    IO.puts(text)
    
    # print objects
    IO.inspect({1,%Person{age: 30,name: "Ram"}})
    
    # debugging pipes
    1..5
    |> Enum.map(fn a -> a + 2 end)
    |> tap(&IO.inspect/1)
    |> Enum.reduce(fn l,r -> l+r end)
    
```

---

### Manipulating Nested Data
* **`put_in/3`:** `data = %{a: %{b: 1}}; put_in(data, [:a, :b], 2)`
* **`update_in/3`:** `data = %{a: %{b: 1}}; update_in(data, [:a, :b], &(&1 + 1))`
```bash
iex(4)> my_map = %{user: %{name: "Alice", age: 30}, preferences: %{theme: "dark"}}
    %{user: %{name: "Alice", age: 30}, preferences: %{theme: "dark"}}
iex(5)> updated_map = update_in(my_map, [:user, :age], fn age -> age + 1 end)
    %{user: %{name: "Alice", age: 31}, preferences: %{theme: "dark"}}
iex(6)>  my_map = %{items: [%{id: 1, qty: 5}, %{id: 2, qty: 10}]}
    %{items: [%{id: 1, qty: 5}, %{id: 2, qty: 10}]}
iex(7)> updated_map = update_in(my_map, [:items, Access.at(0), :qty], fn qty -> qty * 2 end)
    %{items: [%{id: 1, qty: 10}, %{id: 2, qty: 10}]}
```

---
