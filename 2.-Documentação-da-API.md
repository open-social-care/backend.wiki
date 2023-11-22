## Configurações da documentação API usando o swagger

1. Para acesso a documentação acessar como no exemplo:

    `localhost/api/documentation`

2. Toda vez que houver alguma alteração em alguma documentação ou for adicionado uma nova deve ser rodado o comando:

    `artisan l5-swagger:generate`

## Exemplos de documentação

### 1. Tipo POST


***
     /**
     * @OA\Post(
     * path="/api/password/email",
     * operationId="Password send recuperation email",
     * tags={"Auth"},
     * summary="User password send recuperation email",
     * description="User password send recuperation email",
     *
     *     @OA\RequestBody(
     *
     *          @OA\JsonContent(
     *              type="object",
     *
     *              @OA\Property(
     *                  type="string",
     *                  default="example@example.com",
     *                  description="email",
     *                  property="email"
     *              ),
     *          ),
     *
     *         @OA\MediaType(
     *            mediaType="multipart/form-data",
     *
     *            @OA\Schema(
     *               type="object",
     *               required={"email"},
     *
     *               @OA\Property(property="email", type="text"),
     *            ),
     *        ),
     *    ),
     *
     *      @OA\Response(
     *          response=200,
     *          description="Password recuperation send Successfully",
     *       ),
     *      @OA\Response(
     *          response=422,
     *          description="Unprocessable Entity",
     *       ),
     *      @OA\Response(response=400, description="Bad request"),
     *      @OA\Response(response=404, description="Resource Not Found"),
     * )
     */

### 2. Tipo GET


***
    /**
     * @OA\Get(
     *     path="/api/user/{id}",
     *     operationId="GetUserById",
     *     tags={"User"},
     *     summary="Get user by ID",
     *     description="Get user details by providing user ID",
     *     @OA\Parameter(
     *         name="id",
     *         in="path",
     *         description="ID of the user",
     *         required=true,
     *         @OA\Schema(
     *             type="integer",
     *             format="int64"
     *         )
     *     ),
     *     @OA\Response(
     *         response=200,
     *         description="User details retrieved successfully",
     *         @OA\JsonContent(
     *             type="object",
     *             @OA\Property(property="id", type="integer"),
     *             @OA\Property(property="name", type="string"),
     *             @OA\Property(property="email", type="string"),
     *             // Add other properties as needed
     *         )
     *     ),
     *     @OA\Response(
     *         response=404,
     *         description="User not found"
     *     ),
     *     security={
     *         {"api_key": {}}
     *     }
     * )
     */

Observações: 

* A documentação é colocada em cima de um método do Controller como comentário;
* Se a rota tiver algum parâmetro basta adicionar junto da documentação o @OA\Parameter() e suas informações como no exemplo: 

***
     *     @OA\Parameter(
     *         name="id",
     *         in="path",
     *         description="ID of the user",
     *         required=true,
     *         @OA\Schema(
     *             type="integer",
     *             format="int64"
     *         )
     *     ),

* Se a rota tiver segurança do token (usuário precisa estar autenticado), basta adicionar junto na documentação @OA\SecurityScheme() e a chave security, como no exemplo:


***
      *      @OA\SecurityScheme(
     *          securityScheme="bearerAuth",
     *          in="header",
     *          name="bearerAuth",
     *          type="http",
     *          scheme="bearer",
     *          bearerFormat="JWT",
     *       ),
     * security={{"bearer_token":{}}},