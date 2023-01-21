
<a id='Example.jl-Documentation'></a>

<a id='Example.jl-Documentation-1'></a>

# Example.jl Documentation

- [Example.jl Documentation](index.md#Example.jl-Documentation)
    - [Package idea](index.md#Package-idea)
    - [ULBound structs](index.md#ULBound-structs)
    - [ULBound functions](index.md#ULBound-functions)
    - [ULBound{<: Model} struct instance](index.md#ULBound{:-Model}-struct-instance)
    - [Index](index.md#Index)
- [Example.jl Documentation](index.md#Example.jl-Documentation-2)


<a id='Package-idea'></a>

<a id='Package-idea-1'></a>

## Package idea


<a id='ULBound-structs'></a>

<a id='ULBound-structs-1'></a>

## ULBound structs

<a id='BBforILP.ULBoundNode' href='#BBforILP.ULBoundNode'>#</a>
**`BBforILP.ULBoundNode`** &mdash; *Type*.



```julia
ULBoundNode{T} <: AbstractNode{T}
```

A problem instance struct to hold a node in ULBound tree. The struct is generic, so it is possible to  implement few methods to get your custom problem instance struct working.

<a id='BBforILP.ULBoundTree' href='#BBforILP.ULBoundTree'>#</a>
**`BBforILP.ULBoundTree`** &mdash; *Type*.



```julia
ULBoundTree{T}
```

The tree structure holds some shared variables for [`ULBoundNode{T}`](index.md#BBforILP.ULBoundNode) for less verbose implementation.


<a id='ULBound-functions'></a>

<a id='ULBound-functions-1'></a>

## ULBound functions

<a id='BBforILP.solution_value-Tuple{ULBoundTree}' href='#BBforILP.solution_value-Tuple{ULBoundTree}'>#</a>
**`BBforILP.solution_value`** &mdash; *Method*.



solution_value(trunk::ULBoundTree)

The method for retrieving the objective value from the tree structure.

<a id='BBforILP.solution_args-Tuple{ULBoundTree}' href='#BBforILP.solution_args-Tuple{ULBoundTree}'>#</a>
**`BBforILP.solution_args`** &mdash; *Method*.



solution_args(trunk::ULBoundTree)

The method for retrieving the arguments which produce the objective value [`solution_value(trunk::ULBoundTree)`](index.md#BBforILP.solution_value-Tuple{ULBoundTree}).

<a id='BBforILP.solve!-Tuple{ULBoundTree}' href='#BBforILP.solve!-Tuple{ULBoundTree}'>#</a>
**`BBforILP.solve!`** &mdash; *Method*.



solve!(trunk::ULBoundTree)

The method for calling the solver. The results can be later retrieved by [`solution_value(trunk::ULBoundTree)`](index.md#BBforILP.solution_value-Tuple{ULBoundTree})


<a id='ULBound{:-Model}-struct-instance'></a>

<a id='ULBound{:-Model}-struct-instance-1'></a>

## ULBound{<: Model} struct instance

<a id='BBforILP.solve!-Tuple{ULBoundNode{<:Model}}' href='#BBforILP.solve!-Tuple{ULBoundNode{<:Model}}'>#</a>
**`BBforILP.solve!`** &mdash; *Method*.



solve!(node::ULBoundNode{<: Model})

```
The method for calling the solver on the ULBoundNode{<: Model} instance.

This function has to be implemented for each ULBound instance.
```


!!! warning "Missing docstring."
    Missing docstring for `get_result(node::ULBoundNode{<: Model})`. Check Documenter's build log for details.



!!! warning "Missing docstring."
    Missing docstring for `get_arg_values(node::ULBoundNode{<: Model})`. Check Documenter's build log for details.



<a id='Index'></a>

<a id='Index-1'></a>

## Index

- [`BBforILP.ULBoundNode`](index.md#BBforILP.ULBoundNode)
- [`BBforILP.ULBoundTree`](index.md#BBforILP.ULBoundTree)
- [`BBforILP.solution_args`](index.md#BBforILP.solution_args-Tuple{ULBoundTree})
- [`BBforILP.solution_value`](index.md#BBforILP.solution_value-Tuple{ULBoundTree})
- [`BBforILP.solve!`](index.md#BBforILP.solve!-Tuple{ULBoundTree})
- [`BBforILP.solve!`](index.md#BBforILP.solve!-Tuple{ULBoundNode{<:Model}})


<a id='Example.jl-Documentation-2'></a>

# Example.jl Documentation

