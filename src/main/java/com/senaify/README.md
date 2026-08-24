## Mudanças que fiz (e que tive dificuldade)

### Fiz que nem pediu na atividade, só mexi nos repository sem renomear e alterar nada fora deles.



## No ArtistaRepository:
(aqui tive um pouco de dificuldade em usar o Query, então no findByNomeContem copiei do buscarPorNomeParecido ).


mudei de findByPais pra findByNacionalidade(String nacionalidade), e o findByPais logo abaixo tambem.

## No MusicaRepository

deixei o mesmo nome do findByGeneroIgual, e resolvi com o Query.

no buscarMusicasLongas, troquei de duracao_segundos pra m.duracaoSegundos

## E no ArtistaRepository

alterei o List<Estatistica> pra Long buscarTotalReproducoesPorArtista

e por o JPQL trabalhar com nomes de entidades, troquei o @Query("SELECT e FROM estatistica e, pra FROM Estatistica e


as maiores dificuldades ainda são com SQL em geral, e notar pequenos erros, que nem esse do ArtistaRepository, que precisei de ajuda
pra conseguir concluir, mas de todo modo acho que são poucas as dificuldades comparado a isso.

