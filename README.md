/*
 Secure Authentication Project in C

 Projeto desenvolvido em C com foco em Segurança da Informação.
 Demonstra a geração e comparação de hash de senhas usando SHA-256,
 sem armazenar a senha em texto puro.

 Autor: Junio Lopes Belchior
 Finalidade: Portfólio profissional
*/

#include <stdio.h>
#include <string.h>
#include <openssl/sha.h>

#define HASH_SIZE 64

// Função responsável por gerar o hash SHA-256 da senha
void gerar_hash(const char *senha, char *hash_output) {
    unsigned char hash[SHA256_DIGEST_LENGTH];

    // Gera o hash a partir da senha
    SHA256((unsigned char *)senha, strlen(senha), hash);

    // Converte o hash para formato hexadecimal
    for (int i = 0; i < SHA256_DIGEST_LENGTH; i++) {
        sprintf(hash_output + (i * 2), "%02x", hash[i]);
    }

    hash_output[HASH_SIZE] = '\0';
}

// Função que compara a senha digitada com o hash armazenado
int comparar_hash(const char *senha_digitada, const char *hash_armazenado) {
    char hash_digitado[HASH_SIZE + 1];

    // Gera o hash da senha digitada no login
    gerar_hash(senha_digitada, hash_digitado);

    // Compara os hashes
    return strcmp(hash_digitado, hash_armazenado) == 0;
}

int main() {
    char senha[100];
    char senha_login[100];
    char hash_armazenado[HASH_SIZE + 1];

    // Cadastro do usuário
    printf("=== Cadastro ===\n");
    printf("Crie uma senha: ");
    fgets(senha, sizeof(senha), stdin);
    senha[strcspn(senha, "\n")] = 0;

    // Gera e armazena apenas o hash da senha
    gerar_hash(senha, hash_armazenado);

    printf("\nHash armazenado com segurança:\n%s\n", hash_armazenado);

    // Login do usuário
    printf("\n=== Login ===\n");
    printf("Digite sua senha: ");
    fgets(senha_login, sizeof(senha_login), stdin);
    senha_login[strcspn(senha_login, "\n")] = 0;

    // Verificação da senha
    if (comparar_hash(senha_login, hash_armazenado)) {
        printf("\n Acesso autorizado\n");
    } else {
        printf("\n Acesso negado\n");
    }

    return 0;
}
