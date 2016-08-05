Welcome to the kalmanfilter wiki!

# log likelihood

- l(\theta) = ln p(X,Z|\theta) = 
    ln p(z_{0}|\mu_{0},P_{0})+
    \sum_{n=2}^{N} ln p(z_{n}|z_{n-1},F,Q)+
    \sum_{n=1}^{N} ln p(x_{n}|z_{n},H,R) 

- ln Normal(x|\mu,\Sigma) = - D/2 ln(2 * \pi) -1/2log(abs(\Sigma)) -1/2 (x- \mu) \Sigma^{-1}(x- \mu)

# reference
- https://users.aalto.fi/~ssarkka/pub/cup_book_online_20131111.pdf