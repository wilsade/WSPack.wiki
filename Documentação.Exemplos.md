<html>

<body>
  <div>
    <h2>Summary default</h2>
    <img src="https://i.imgur.com/EtNiVg5.png">
    <p>Ao documentar, ao invés de gerar o esqueleto do summary em branco, o nome do Tipo/Membro será preenchido.</p>
    <img src="https://i.imgur.com/OqAdJJV.gif">
  </div>

  <hr/>
  <div>
    <h2>Procurar documentação no mesmo aquivo</h2>
    <img src="https://i.imgur.com/bbba5c6.png"/>
    <p>Ao documentar qualquer Tipo ou Membro, busca por summary no mesmo arquivo por Tipo/Membro que tenha o mesmo nome do elemento que está sendo documentado.</p>
    <img src="https://i.imgur.com/uIIipps.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Procurar documentação em classes Bases / Interfaces</h2>
    <p>Considere a classe Conta definida no arquivo Conta.cs</p>
    <img src="https://i.imgur.com/4CmSbZF.png"/>
    <p>Geração de documentação da classe filha ContaCorrente definida no arquivo ContaCorrente.cs</p>
    <img src="https://i.imgur.com/9RFYrh9.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Atualização de summary</h2>
    <p>Ao documentar um Tipo/Membro que já possui summary:
      <ul>
        <li>Mantém o summary já definido;</li>
        <li>Remove parâmetros inexistentes;</li>
        <li>Insere os novos parâmetros;</li>
      </ul>
    </p>
    <img src="https://i.imgur.com/3cvxkCX.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Dicionário</h2>
    <img src="https://i.imgur.com/XB5qyVM.png"/>
    <img src="https://i.imgur.com/Bctr08p.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Separação de palavras</h2>
    <img src="https://i.imgur.com/25tVLt5.png"/>
    <p>Cada palavra presente na string será separada, conforme inicial maiúscula.</p>
    <img src="https://i.imgur.com/UzpqupU.gif"/>
    <h3>Definição de abreviações</h3>
    <img src="https://i.imgur.com/h9kFXEE.png"/>
    <img src="https://i.imgur.com/gTfR6Ak.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Qualquem membro que começa com "Is"</h2>
    <img src="https://i.imgur.com/rJTakMc.png"/>
    <p>O summary será preenchido buscando informações do membro e do tipo.</p>
    <img src="https://i.imgur.com/YDdTvgh.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Métodos construtores</h2>
    <img src="https://i.imgur.com/JAEOs77.png"/>
    <img src="https://i.imgur.com/1vkZ1Tw.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Métodos com começam com "Get"</h2>
    <img src="https://i.imgur.com/fulTM9F.png"/>
    <img src="https://i.imgur.com/4BM8d4e.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Retornam alguma classe de "log"</h2>
    <img src="https://i.imgur.com/OQJZP77.png"/>
    <img src="https://i.imgur.com/HBvbLNo.gif"/>
  </div>

  <hr/>
  <div>
    <h2>Prioridade das regras</h2>
    <p>Considere a seguinte regra já criada:
<ul>
        <li>Válida para qualquer membro;</li>
        <li>Começando com "Is"</li>
        <li>Definção do summary personalizado;</li>
      </ul>    </p>
    <img src="https://i.imgur.com/U8ry1lN.png"/>
    <p>Note que o summary é gerado conforme o esperado:</p>
    <img src="https://i.imgur.com/1CQlHQW.gif"/>
    <p>Ao criar uma regra com maior prioridade:</p>
    <img src="https://i.imgur.com/Y6Yxn6n.png"/>
    <p>A geração do summary pode acontecer de maneira inesperada:</p>
    <img src="https://i.imgur.com/bRC2UTx.gif"/>
  </div>
</body>

</html>