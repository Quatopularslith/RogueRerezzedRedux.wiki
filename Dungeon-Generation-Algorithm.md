# Main alg (called n times)
`comP = n`
    `val chosen = rand.shuffle(getEdges(floor)).head`
    `val shape = chooseShape(chosen._2)`
    `val accepted = jiggle(floor, chosen._2, shape).orElse(jiggle(floor, chosen._2, shape.transpose))`
    `accepted.map(fitShape => {`
        `val doorType = if (rand.nextDouble() > 0.9) SecretDoor else Door`
        `floor += (chosen._1 -> doorType)`
        `addShape(fitShape, floor)`
        `n += 1`
    `})`
