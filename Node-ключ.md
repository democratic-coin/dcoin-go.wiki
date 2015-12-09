Node-ключ есть у каждого [[майнер|майнера]]. Он используется для того, чтобы подписывать новые [[блок|блоки]], а также для подписи следующих транзакций: 
*[[Транзакции#new_pct|new_pct]]
*[[Транзакции#new_reduction|new_reduction]]
*[[Транзакции#new_max_promised_amounts|new_max_promised_amounts]]
*[[Транзакции#new_max_other_currencies|new_max_other_currencies]]
*[[Транзакции#votes_node_new_miner|votes_node_new_miner]]
*[[Транзакции#change_node_key|change_node_key]]
Публичный ключ хранится в таблице [[Описание_таблиц#miners_data|miners_data:node_public_key]]<br>
Приватный ключ также хранится на [[Node|ноде]] в таблице [[Описание_таблиц#my_node_keys|my_node_keys]] для того, чтобы [[блок|блоки]] могли подписываться автоматически.

== См. также ==
* [[Блок]]
* [[Майнер]]
* [[Node]]
