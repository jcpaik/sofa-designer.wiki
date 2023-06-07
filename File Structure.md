

- $E_i$ : $s_i \geq 0$. 
- $L_{i, j, k}$ : The point $p_{i, j}$ is on the left side of $\mathbf{x}_k$. $p_{i, j} \cdot u_0 \leq \mathbf{x}_K \cdot u_0$
- $O_{i, j, k}$ : The point $p_{i, j}$ is on or over $l_k$. $p_{i, j} \cdot v_k \geq p_k - 1$. 

```json
{
    1: "s 1",
    2: "s 2",
}
```

```json
N12: {
    is_leaf: false,
    split_by: 34,
    child_pos: "N45",
    child_neg: "N56",
}
```

Each leaf node $N_i$ comes with a list $\mathbf{i}_i$ of the order of edges appearing in the niche of a cap $K$ in the set of caps $\mathcal{K}_i$ represented by the node $\mathcal{N}_i$. 

```json
N34: {
    is_leaf: true,
    edge_order: [0, 1, 3, -4, 2, 5, 6, 0],
    edge_order_proof: [
		{
            inc_x : {constraint_weights: {-34: "12/34", 45: "45/45"}},
            left_high : {constraint_weights: {}},
            right_above : {},
        },
        {
        },
    ],
    max_area: "12342134/21431234",
    max_area_proof: {
	    arg_max: ["12/34", "56/78"],
	    var_mat: [[],[]], // Check that this conversion + constraint weights 
	    var_mat_inv: [[],[]], // Check that this is a inverse matrix
	    constraint_weights: {-34: "12/34", 45: "45/45"},
    },
}
```

```json
{
    n : 5,
    angles: [{"cos": "23234/234234", "sin": "234234/234324"}, {"cos": "234334", "sin": "24334"},],
    split_values: {
	    1: "E 0 3", 2: "F 3 4", 3: "G 4 5",
    },
    tree: {
        N1: {
        },
        N2: {
        },
    }
}
```
